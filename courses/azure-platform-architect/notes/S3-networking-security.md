# S3: Azure Databricks Networking and Security Fundamentals

Course: [Azure Databricks Platform Architect](https://customer-academy.databricks.com/learn/courses/7541/azure-databricks-platform-architect) (Databricks Academy)

Overlap with S1: the managed resource group, its deny assignment, and the auto-created NAT gateway are in [S1 1.1](S1-workspace-administration.md#11-azure-databricks-service-architecture). The workspace ARM parameters (`customVirtualNetworkId`, `enableNoPublicIp`, `vnetAddressPrefix`), the Networking tab, and what can change after creation are in [S1 1.3 Deploying Workspaces](S1-workspace-administration.md#13-deploying-workspaces). Storage firewall traversal and NCC private endpoints first came up in [S2 2.4](S2-cloud-integrations.md#24-storage-and-key-vault-integration). The notes below cover what this section adds.

---

## 3.1 Managed VNet vs VNet Injection

Lecture, 12 min. Theme: *choose the network before you create the workspace.*

Objectives: choose the network model at creation time and size injected subnets; explain secure cluster connectivity and explicit egress requirements.

### A. Network models: a creation-time decision ⚠️

- Every **classic** workspace needs a VNet for its cluster VMs. Either Azure Databricks creates and locks one for you (**managed VNet**, inside the managed RG), or you bring your own (**VNet injection**).
- **Serverless compute** runs in the Databricks subscription and uses **neither**.

```mermaid
flowchart LR
    A["Classic workspace A<br/>managed VNet"] --> MV
    B["Classic workspace B<br/>VNet injection"] --> HS
    B --> CS
    subgraph MRG["Managed resource group (locked)"]
        MV["Managed VNet<br/>10.139.0.0/16, two subnets, auto NSG"] --> NAT["NAT gateway<br/>auto-created with SCC"]
        ST["Workspace storage account"]
    end
    subgraph YV["Your VNet (injected)"]
        HS["Host subnet<br/>delegated to Microsoft.Databricks/workspaces"]
        CS["Container subnet<br/>delegated, same size"]
        HS --> EG["Your NAT gateway or firewall UDR"]
        CS --> EG
    end
```

| | Managed VNet | VNet injection |
|---|---|---|
| Posture | Quick start, closing door | Production posture |
| Where | Managed RG. **You can't modify it or deploy VMs into it.** | **Your** VNet, same region and subscription as the workspace |
| Addressing | Prefix defaults to **10.139.0.0/16** (`vnetAddressPrefix`) | You pick the CIDR and two subnets delegated to **`Microsoft.Databricks/workspaces`** |
| Egress | With SCC, a **NAT gateway is auto-created and billed** | You own routing, peering, DNS, Private Link, and egress inspection |
| Connectivity | Only a workspace-specific **VNet peering** option | **Required** for on-prem connectivity, egress control, and back-end Private Link |

> **Managed VNet is on its way out for new classic workspaces.** Azure Databricks plans to deprecate creating classic workspaces with a Databricks-managed VNet. For new workspaces it recommends a **serverless workspace** for the simplest start, or **VNet injection** if you need classic. The timeline will be communicated separately, so **treat VNet injection as the default** for any new classic workspace.

### B. VNet injection requirements and sizing ⚠️

| Requirement | Rule |
|---|---|
| VNet address space | CIDR between **/16 and /24**, same region and subscription as the workspace |
| Subnets | Two dedicated subnets: **host** (public) and **container** (private). Same size **recommended** (the smaller one caps capacity). |
| Subnet size | **/26 or larger recommended**, **/28 the smallest** allowed. Names up to 80 characters. |
| Delegation and NSGs | Azure Databricks configures delegation and NSG rules automatically. **Don't modify them.** |
| Exclusivity | Subnets **can't be shared** between workspaces or with other Azure resources. Several workspaces **can share one VNet** with separate subnet pairs. |
| Deployer RBAC | **Network Contributor** on the VNet, or a custom role with `subnets/join/action` and `subnets/write` |
| Immutability | **Subnet CIDRs can't be changed after deployment.** Ask the account team for an expansion, or use the network update preview. |

**The sizing math.** Azure reserves **5 addresses in every subnet**. Each cluster node uses **one IP in the host subnet and one in the container subnet**, so either subnet alone sets the node ceiling:

```
max_nodes = 2^(32 - netmask) - 5
```

| Subnet pair | Max nodes |
|---|---|
| /28 | 11 |
| /26 | **59** |
| /24 | **251** |
| /22 | **1,019** |

Size for **peak concurrent nodes across every classic cluster and classic or pro SQL warehouse** in the workspace (serverless doesn't use these subnets), plus autoscaling headroom, because the CIDR can't be edited later.

More details (expandable in the lesson):

- **Update workspace network configuration** (the lesson says Public Preview, the March 2, 2026 release notes say **GA**, see Course vs docs): an ARM redeploy with API **`2026-01-01`** can move a workspace from managed VNet to VNet injection, move it to a new VNet, or swap in new subnets.
  - Terminate all clusters and jobs first, and keep public network access enabled until the migrated workspace works.
  - Most changes land within **15 minutes**.
  - **Terraform isn't supported.** Workspaces with an **Azure Load Balancer** need the account team. A **back-end Private Link** connection breaks **when you move to a new VNet** (per the docs), and you delete the old endpoint and recreate it.
  - Same facts as [S1 1.3 D](S1-workspace-administration.md#13-deploying-workspaces).
- **Multiple workspaces per VNet:** fine, each with its own subnet pair and, by recommendation, its **own NSG**. Add explicit **Deny** rules on other subnets in the same or peered VNets so cluster traffic stays inside its pair.
- **Matching sizes:** Databricks recommends the two subnets be the same size, because a node uses one address in each.

### C. Secure cluster connectivity and the auto-managed NSG ⚠️

- **Secure cluster connectivity (SCC)**, also called **No Public IP (NPIP)**: cluster VMs have **no public IPs** and the VNet has **no open inbound ports**.
- At cluster creation, each cluster opens an **outbound connection on 443** to the **SCC relay** (per-region relay hostnames, such as `tunnel.{region}.azuredatabricks.net`, are listed on the [IP addresses and domains](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) page, see 3.2). That's a different address from the web app and REST API. The control plane sends admin requests back through that tunnel.
- With or without SCC, traffic between the compute plane VNet and the control plane stays on the **Microsoft backbone**.

| Default on | Enable on an existing workspace | Egress with SCC |
|---|---|---|
| Portal Networking tab defaults SCC to **Yes** | **Requires VNet injection** | Attach an **Azure NAT gateway to both subnets** for a stable egress IP |
| ARM `enableNoPublicIp` defaults to **true from API `2024-05-01`**. Omit it and you get SCC. | **Stop all classic compute**, then update via portal, ARM, or azurerm **3.41.0+** | Or route through a **firewall with UDRs** (3.2) |
| Databricks has announced SCC will become **mandatory** for all classic workspaces | The update can take **more than 15 minutes**. Rollback is temporary only. | **Don't use an egress load balancer**: SNAT port exhaustion risk |

**The NSG rules Azure Databricks manages for you** (provisioned through subnet delegation, required for the workspace to work, **never edit or delete**):

| Direction | Source | Destination | Ports | Purpose |
|---|---|---|---|---|
| Inbound | VirtualNetwork | VirtualNetwork | Any | Intra-cluster traffic |
| Inbound | AzureDatabricks tag (**only if SCC is off**) | VirtualNetwork | 22, 5557 | Control plane to public-IP clusters |
| Outbound | VirtualNetwork | **AzureDatabricks** tag | 443, 3306, 8443-8451 | 443 infrastructure and repos, 3306 metastore, 8443 control plane API, 8444 UC logging and lineage, 8445-8451 reserved |
| Outbound | VirtualNetwork | **Storage** tag | 443 | Artifact, log, and workspace storage |
| Outbound | VirtualNetwork | **EventHub** tag | 9093 | Telemetry |
| Outbound | VirtualNetwork | **Sql** tag | 3306 | Legacy Hive metastore (being removed for new workspaces) |
| Outbound | VirtualNetwork | VirtualNetwork | Any | Intra-VNet |

- The workspace property **`requiredNsgRules`** switches between **`AllRules`** (default) and **`NoAzureDatabricksRules`** (back-end Private Link, covered in 3.3).
- If you restrict outbound further, open ports **111 and 2049** for some library installs.

### D. Explicit egress: default outbound access is gone ⚠️

> **Azure default outbound access retirement.** For virtual network API versions released **after March 31, 2026**, subnets in new VNets are created with **`defaultOutboundAccess = false`**. VMs in those subnets can't reach the internet, or Microsoft public endpoints, without an explicit outbound path. Existing VNets are unchanged. The portal already defaults to private subnets. Deployments that pin an earlier API version (including Terraform providers that do) keep the old behavior.

For a VNet-injected workspace this makes egress design **mandatory**. New workspaces need an explicit outbound method **before the first cluster can reach the control plane**:

| Method | Verdict |
|---|---|
| **NAT gateway** | Azure's recommended method for most cases. Attach one to **both** Databricks subnets. Stable egress IP, no inspection. |
| **Firewall via UDR** | Route `0.0.0.0/0` to Azure Firewall or an NVA in a hub VNet. Inspection, FQDN allow-lists, and the exfiltration controls of 3.2. |
| Not recommended | Outbound rules on a standard **load balancer** (Databricks warns against them with SCC), and **public IPs on NICs**, which SCC rules out |

**Route caveat on private subnets:** UDRs with next hop type **Internet** stop working on a private subnet unless an explicit outbound method exists. A service-tag route with next hop Internet **bypasses the firewall's `0.0.0.0/0` route**, so the firewall can't provide outbound for that traffic. Either attach a NAT gateway, or drop or change the bypass routes so that traffic goes through the firewall (3.2).

### Key takeaways

- Managed VNet: zero configuration, locked, being retired for new classic workspaces. VNet injection is the production default.
- VNet /16 to /24, two delegated subnets (same size recommended), /26 or larger recommended. CIDRs can't be edited after deployment.
- Each node uses one IP in each subnet: max nodes = 2^(32 − netmask) − 5.
- SCC (No Public IP) is on by default and becoming mandatory. The NSG rules are auto-managed, never edit them.
- Subnets in new VNets created with VNet API versions released after March 31, 2026 have no default outbound access (older pinned API versions keep it): attach a NAT gateway or route through a firewall before the first cluster launch.

### Course vs docs

- **Matches the docs** (pages updated Oct to Nov 2026): /16 to /24 VNet, /26 recommended and /28 the minimum, 80-character names, no subnet sharing, Network Contributor or `subnets/join/action` + `subnets/write`, CIDRs fixed after deployment, `enableNoPublicIp` true from `2024-05-01`, azurerm 3.41.0+, ports 111 and 2049, the NSG rule table, and `requiredNsgRules`.
- **Same-size subnets are a recommendation, not a rule.** The docs say "we recommend the size of the subnets match." The lesson's requirements table reads like a hard requirement.
- **Private Link breakage is narrower in the docs.** The update-workspaces page says the old back-end Private Link connection breaks *after migrating to a new VNet*. The lesson (and my [S1 1.3](S1-workspace-administration.md#13-deploying-workspaces) note) says it more broadly. "Within fifteen minutes" is "most changes," not a guarantee.
- **Network update status conflict:** the [March 2026 release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/march) say "Update workspace network configuration to VNet injection is now GA" (March 2, 2026). The lesson, and the VNet injection page (updated 2026-11-02), still say Public Preview. Treat it as GA but recheck.
- **Not in the current docs:** the 10.139.0.0/16 managed VNet default (S1 1.1 has the same claim from the course). The SCC page gives no relay hostname, but the IP addresses and domains page lists one or two per region (see 3.2).
- **Firewall UDR as SCC egress:** the SCC page lists only a NAT gateway (and "don't use an egress load balancer"). The firewall option comes from the egress architecture docs, which 3.2 covers.
- **Default outbound access wording:** the docs say *subnets in new VNets* get `defaultOutboundAccess = false` for API versions released after March 31, 2026. Same meaning as the lesson.
- **Dates still open:** managed VNet deprecation for new classic workspaces and mandatory SCC are both announced with **no date** yet (What's coming, updated 2026-11-25). Recheck before the exam.

### Official references (from the lesson, checked 2026-10-27)

- [Classic compute plane networking](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/)
- [Deploy in your VNet (VNet injection)](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject)
- [Peer virtual networks](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-peering)
- [Secure cluster connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity)
- [What's coming](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming)
- [Default outbound access in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)
- [Update workspace network configuration](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/update-workspaces)

### ⚡ Quick review

- [ ] Which compute uses neither a managed VNet nor VNet injection?
- [ ] 3 things you can do with VNet injection that a managed VNet can't
- [ ] What's happening to managed VNet for new classic workspaces, and what does Databricks recommend instead?
- [ ] VNet CIDR range, recommended and minimum subnet sizes
- [ ] Max nodes for a /26 pair? A /24 pair? Why can't you just resize later?
- [ ] Can two workspaces share a VNet? A subnet?
- [ ] Azure role needed to deploy into your VNet
- [ ] SCC: what's the relay, which port, and which direction?
- [ ] Which ARM parameter and API version make SCC the default?
- [ ] Prerequisites to turn on SCC for an existing workspace
- [ ] Which inbound NSG rule disappears with SCC?
- [ ] `requiredNsgRules` values and when you'd change it
- [ ] What changed for new VNets after March 31, 2026, and what must exist before the first cluster?
- [ ] Two recommended egress methods, and two not recommended ones

---

## 3.2 Egress Control with UDRs and Firewalls

Lecture, 12 min. Theme: *deciding what your clusters may talk to.*

Objectives: route classic egress through hub inspection with the correct exceptions; handle DNS, the legacy metastore, and on-prem paths.

A NAT gateway alone (3.1 D) lets clusters reach **anything**. Regulated estates put Azure Firewall in a hub, keep Databricks control plane traffic on a bypass, and bring on-prem systems in over ExpressRoute.

### A. Hub-and-spoke inspection ⚠️

> **UDR = user-defined route.** A route you add to an Azure **route table** and attach to a subnet. It overrides Azure's default **system routes**, which send internet-bound traffic straight out. Each route is an address prefix (a CIDR or a service tag) plus a **next hop type**: Internet, Virtual appliance (a firewall's private IP), Virtual network gateway, VNet, or None (drop).

- Each workspace is **VNet-injected into a spoke**. A UDR sends everything not bound for Azure Databricks services to **Azure Firewall** (or an NVA) in the **hub**. The firewall applies **FQDN allow-lists** before traffic reaches the internet.

```mermaid
flowchart LR
    subgraph P["Spoke VNet: prod workspace"]
        H["Host subnet"]
        C["Container subnet"]
        RT["Route table<br/>0.0.0.0/0 to firewall<br/>service tags to Internet"]
    end
    S["Spoke VNet: staging workspace<br/>host + container subnets"]
    subgraph HUB["Hub VNet"]
        FW["Azure Firewall<br/>app rules: FQDN allow-list<br/>network rules: metastore, Event Hubs"]
        GW["ExpressRoute / VPN gateway"]
    end
    H --- RT
    C --- RT
    RT -- "0.0.0.0/0" --> FW
    S --> FW
    S --> GW
    FW --> NET["Internet"]
    GW --> ONP["On-premises"]
    RT -- "AzureDatabricks, Storage, EventHub tags" --> CP["Azure Databricks control plane<br/>SCC relay, artifact storage"]
```

More details (expandable in the lesson):

- **One route table, both subnets.** Associate the same route table with the host and container subnets. You need a route for every type of outbound connection.
- **Bypass with service tags.** Databricks recommends routing the `AzureDatabricks`, `Storage`, and `EventHub` tags **straight to next hop Internet**. Control plane, artifact, and telemetry traffic then never queues behind the firewall and never breaks when IPs change.
- **Everything else through the firewall:** `0.0.0.0/0` with next hop **Virtual appliance** and the firewall's **private IP**. Allow public package repositories there if clusters install libraries.
- **Peering:** spoke-to-hub peering with **gateway transit** lets clusters reach on-prem over ExpressRoute or VPN without touching the internet path.

### B. The UDR contract ⚠️

The documented route table for a VNet-injected workspace, using service tags (recommended):

| Address prefix | Next hop | Notes |
|---|---|---|
| `AzureDatabricks` | Internet | Control plane, SCC relay, web app IPs. **Not required when back-end Private Link is enabled.** |
| `Storage` (regional, e.g. `Storage.AustraliaEast`) | Internet | Artifact, log, system tables, and workspace storage |
| `EventHub` (regional) | Internet | Telemetry on port **9093** |
| `AzureActiveDirectory` (Entra ID tag) | Internet | **Optional:** Entra sign-in and Graph |
| `0.0.0.0/0` | **Virtual appliance** | Firewall private IP: everything else |

> **Secondary-region storage.** Some artifact endpoints live in a paired region: West US uses West US 2, West Europe uses North Europe, **Australia East uses Australia Southeast**, Japan East uses Japan West. If you scope the Storage tag by region, **add the secondary region too**, e.g. both `Storage.AustraliaEast` and `Storage.AustraliaSoutheast`.

**If your organization forbids service tags:** use the per-region IP routes from the *IP addresses and domains* page:
- SCC relay IP (or the control plane NAT IP when SCC is off), web app IP, metastore IP
- Artifact and log Blob storage IPs, workspace storage Blob and ADLS endpoint IPs
- The Event Hubs IP

Each route uses next hop Internet. **These IPs change over time**, which is why service tags are preferred. With **Private Link** enabled, only the **metastore, artifact, log, and Event Hubs** routes remain.

Reminder from 3.1 D: on a **private subnet** (new VNet API after March 31, 2026), the next-hop-Internet bypass routes need a NAT gateway, or the traffic has to go through the firewall instead.

### C. Firewall rules, DNS, and the legacy metastore ⚠️

| Application rules (FQDN) | Network rules | DNS |
|---|---|---|
| **Prefer names over IPs**: control plane addresses churn, hostnames don't | Regional artifact, log, and system tables storage on **443** (Australia East: `dbartifactsprodauste` and its `arprodaustea1`–`arprodaustea15` siblings, `dblogprodausteast` (Blob), `ucstprdauste` (dfs)) | Custom DNS servers are supported in injected VNets |
| HTTPS and WebSocket to `*.azuredatabricks.net`, or per workspace `adb-{workspace-id}.{n}.azuredatabricks.net` and `adb-dp-{workspace-id}.{n}.azuredatabricks.net` | Event Hubs `prod-australiaeast-observabilityeventhubs.servicebus.windows.net` on **9093** | Forward the names you don't own to the Azure resolver **`168.63.129.16`** |
| UI asset CDNs: `ui-assets.azuredatabricks.net`, `databricks-ui-assets-v2-gsd4bmhzapcyenec.b02.azurefd.net`, `*.cloud.databricksusercontent.com` | Legacy Hive metastore `consolidated-australiaeast-prod-metastore.mysql.database.azure.com` (and its `-addl-1` twin) on **3306** | For Private Link, conditionally forward `*.azuredatabricks.net`, `*.privatelink.azuredatabricks.net`, and `*.databricksapps.com` |
| SCC relay `tunnel.{region}.azuredatabricks.net` on 443. Where the region list shows **two relay names, allow both**. | A **service endpoint policy** with the `/services/Azure/Databricks` alias replaces the storage rules for Databricks-managed accounts (workspaces created **on or after July 14, 2025**) | A linked private DNS zone is consulted only through 168.63.129.16, so link the zone and forward to it |
| | | **Windows DNS forwarders** need a forwarding timeout **above 4 seconds** so Azure recursive DNS can complete |

> **Port 3306 is a legacy Hive metastore requirement.** The `Sql` NSG rule and the 3306 firewall exception exist for the workspace-level legacy Hive metastore. Databricks is **removing that NSG requirement for newly created workspaces**. Follow the current UDR requirements and the NSG rules provisioned for *your* workspace. **Using Unity Catalog alone isn't a documented reason to remove 3306.**

> **On-premises paths.** Put an ExpressRoute or VPN gateway in a transit/hub VNet. Peer the workspace VNet with **Use remote gateways** (Allow gateway transit on the hub side). Enable **BGP route propagation** on the Databricks route table. Clusters then reach internal databases privately, and the firewall route still governs the internet.

### D. The layered exfiltration defense ⚠️

Databricks publishes a *data exfiltration protection* reference architecture for Azure. Each layer closes a path the others can't:

| Layer | Defeats |
|---|---|
| **0: Don't use DBFS root for data** | A whole class of accidents. Application data belongs in **UC volumes and external locations**, not the workspace storage account. |
| **1: SCC + VNet injection** | Inbound attack surface. No public IPs, no open ports, the relay does the talking. |
| **2: Firewall FQDN rules** | Bulk exfiltration to arbitrary internet hosts, and unvetted package sources |
| **3: Private endpoints to data services** | Private access to the configured resources. But a **broad Storage service-tag bypass still allows traffic to other storage accounts**, so add destination controls such as **service endpoint policies** where supported. |
| **4: Unity Catalog + audit** | Credential misuse inside allowed paths. Grants limit reach, and `system.access.audit` records it. |
| **5: Serverless network policies + NCC** | The same threats for **serverless**, where UDRs and NSGs don't apply (3.4) |

### Key takeaways

- Hub-and-spoke: `0.0.0.0/0` to the firewall, with the AzureDatabricks, Storage, and EventHub service tags going straight to next hop Internet.
- Scope Storage by region and remember the paired secondary region (Australia East needs Australia Southeast).
- Filter by FQDN in application rules: control plane IPs change, names don't.
- Keep the documented 3306 requirements for your actual workspace. A future change for new workspaces isn't a migration instruction.
- Custom DNS must forward to 168.63.129.16. ExpressRoute or VPN arrives through a peered gateway with route propagation.

### Course vs docs

- **Matches the docs** (UDR page updated 2026-09-11, firewall rules 2026-10-28): the service-tag route table, one route table on both subnets, the secondary-region Storage tag rule, the IP-route fallback list, and the routes that remain with Private Link. Also the UI CDN domains, `adb-` / `adb-dp-` names, Event Hubs 9093, the 168.63.129.16 forwarder, the 4-second Windows timeout, and Use remote gateways plus BGP propagation.
- **3306 messaging is mixed in the docs.** The VNet injection page says Databricks is removing the 3306 requirement for new workspaces. The UDR page still says "you must also open port 3306" for the legacy metastore. The lesson's advice (follow what your workspace actually provisions) is the safe reading.
- **Relay hostname pattern isn't universal.** The IP addresses and domains page lists relays per region, sometimes two. Sovereign clouds use other domains (`databricks.azure.cn`, `databricks.azure.us`), and some names don't follow `tunnel.{region}`. Copy names from the table, don't build them.
- **The 0.0.0.0/0 → virtual appliance route** is on the on-prem networking page, not the UDR page.
- **Not found on the cited pages:** the four region pairs (the docs only give Japan East/West as the example), the `/services/Azure/Databricks` service endpoint policy alias and its July 14, 2025 date, and the `*.databricksapps.com` conditional forwarder. They may be on pages the lesson doesn't cite (custom DNS, service endpoint policies). Recheck before relying on them.
- **The exfiltration protection blog** is a Databricks blog post, not versioned docs, and I couldn't open it. Treat the layer list as the course's framing.
- **DBFS root as "layer 0"** matches the general guidance that DBFS root and mounts are legacy and data belongs in UC volumes and external locations.

### Official references (from the lesson, checked 2026-10-27)

- [User-defined route settings](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/udr)
- [Connect to on-premises networks](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network)
- [IP addresses and domains by region](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region)
- [Firewall rules](https://learn.microsoft.com/en-us/azure/databricks/resources/firewall-rules)
- [Azure service tags overview](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview)
- [Name resolution for VMs and role instances](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances)
- [Data exfiltration protection with Azure Databricks (blog)](https://www.databricks.com/blog/data-exfiltration-protection-with-azure-databricks)
- [Deploy in your VNet (VNet injection)](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject)
- [What's coming](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming)

### ⚡ Quick review

- [ ] Draw the hub-and-spoke: which traffic goes to the firewall, which bypasses it?
- [ ] The 4 required or optional service-tag routes and their next hop. Which one drops with back-end Private Link?
- [ ] Why does Australia East need two Storage tags?
- [ ] No service tags allowed: which IP routes do you need, and why is it fragile?
- [ ] Why FQDN application rules rather than IP network rules?
- [ ] What's port 3306 for, and can you remove it because you use Unity Catalog?
- [ ] Custom DNS: forwarder IP, Private Link conditional forwarders, Windows timeout
- [ ] On-prem: which peering setting and which route table setting?
- [ ] The exfiltration layers: what does each one defeat? Why doesn't a private endpoint alone stop exfiltration to another storage account?

---

## 3.3 Azure Private Link

Lecture, 12 min. Theme: *taking the internet out of the conversation.*

Objectives: implement front-end and back-end Private Link; choose the deployment shape (dedicated web auth workspace vs existing workspace).

Private Link removes the internet from the Databricks conversation:
- **Back-end**: clusters reach the control plane through a private endpoint in the **workspace VNet**.
- **Front-end**: users reach the workspace through a private endpoint in a **transit (hub) VNet**.

### A. Requirements and sub-resources ⚠️

> **Entry requirements:** **Premium plan + VNet injection + secure cluster connectivity** for front-end, back-end, and complete private isolation. Only **serverless-only** private connectivity (NCC private endpoints, 3.4) needs Premium alone.

```mermaid
flowchart LR
    subgraph CORP["Corporate network"]
        U["Users"]
    end
    subgraph HUB["Transit (hub) VNet"]
        FE["Front-end private endpoint<br/>databricks_ui_api"]
        BA["Browser auth endpoint<br/>browser_authentication"]
    end
    subgraph WS["Workspace VNet (injected)"]
        CL["Clusters"]
        BE["Back-end private endpoint<br/>databricks_ui_api, dedicated subnet"]
    end
    CP["Azure Databricks control plane<br/>regional Private Link service"]
    U --> FE
    U -. "SSO callback" .-> BA
    CL --> BE
    FE --> CP
    BA --> CP
    BE --> CP
```

| Sub-resource (group ID) | Purpose | Status |
|---|---|---|
| **`databricks_ui_api`** | The primary endpoint: REST API and UI traffic, for **both front-end** (users → workspace) **and back-end** (clusters → control plane) | GA |
| **`browser_authentication`** | Makes SSO web login work over the private path. **One per region and private DNS zone.** | GA |
| **`general_access`** | Account console and account-level services, custom account URLs. One endpoint can serve workspaces in several regions. Registered in the account console. | **Beta** (account-level). Custom URLs are Public Preview. |
| **`service_direct`** | Performance-intensive services such as **Zerobus Ingest** and **Lakebase Autoscaling** | Public Preview |

### B. Choosing the deployment shape ⚠️

The `browser_authentication` endpoint is **shared by every workspace in a region**, which forces one decision: where does it live?

| Dedicated private web auth workspace | Host the endpoint on an existing workspace |
|---|---|
| **Production best practice** (older material: the *standard* deployment) | **Alternative configuration** (older material: the *simplified* deployment) |
| One tiny workspace per region whose only job is to host `browser_authentication` | Simpler: the endpoint sits on a workspace you already have |
| SCC on, VNet injection, public network access **Disabled**, NSG rules **`NoAzureDatabricksRules`** | Fine for non-production, or when you're sure there will only ever be **one workspace in the region** |
| Name it clearly (e.g. `WEB_AUTH_DO_NOT_DELETE_australiaeast`) and add a **Delete lock** | **Delete that workspace and web login fails for every other workspace in the region** |
| Run **no workloads** and add **no other private endpoints** to it | |

**Subnet sizing guidance:**
- Transit VNet private endpoint subnet: **/26 to /25**
- Web auth workspace subnets: **/28 or /27**
- Workspace VNet private endpoint subnet (back-end): **/27**
- The network must follow the Microsoft **hub-spoke** pattern: endpoints in the hub, workspaces in spokes.

### C. Back-end, front-end, and locking public access ⚠️

| Scenario | Workspace public network access | Required NSG rules | Private endpoints |
|---|---|---|---|
| Front-end only | Enabled | `AllRules` | `databricks_ui_api` (front-end), `browser_authentication`, `general_access` for account-level access |
| Back-end only | Enabled | **`NoAzureDatabricksRules`** | `databricks_ui_api` in the workspace VNet |
| Serverless only | No change | N/A | NCC private endpoint rules (3.4) |
| **Complete private isolation** | **Disabled** | **`NoAzureDatabricksRules`** | All of the above |

More details (expandable in the lesson):

- **Back-end:**
  - Create the `databricks_ui_api` endpoint in a **dedicated subnet** of the workspace VNet.
  - Set `requiredNsgRules` to **`NoAzureDatabricksRules`**. On an existing workspace, stop all compute first. The change can take over 15 minutes.
  - Don't deploy the managed NAT gateway.
  - **One set of back-end endpoints can serve every workspace in that VNet and region.**
- **Front-end:** users reach the workspace through the endpoint in the transit VNet over ExpressRoute or VPN. Two models:
  - **No public access** (`publicNetworkAccess = Disabled`)
  - **Hybrid access**: Private Link plus public access filtered by IP access lists and context-based ingress policies
- **Interplay with IP access lists:** with public access Enabled, IP access lists are evaluated on **public requests only**. Private Link traffic carries private IPs and can't be blocked by them. With public access Disabled, all public ingress is blocked and the lists aren't evaluated.
- **Serverless compute doesn't use your back-end endpoints.** Its private connectivity is the NCC mechanism (3.4).
- **Private endpoint subnet NSG:** if network policies are enabled on that subnet, its NSG must allow inbound **443, 6666, 3306, and 8443-8451**.

Why `NoAzureDatabricksRules` for back-end: with the private endpoint carrying cluster → control plane traffic, the auto-managed outbound rules to the `AzureDatabricks` tag (3.1 C) aren't needed. That's the same reason the `AzureDatabricks` UDR drops out (3.2 B).

> **The classic lockout.** Disable public network access **only after** the front-end endpoint and DNS are proven from the corporate network. When updating workspace networking, do it in **two steps**: keep public access on while you verify the private path, then disable it. Otherwise nobody can reach the UI to fix it.

### D. DNS and troubleshooting ⚠️

| The private DNS zone | Custom DNS | Failure signatures |
|---|---|---|
| Zone name **`privatelink.azuredatabricks.net`** | Conditional forwarders for `*.azuredatabricks.net`, `*.privatelink.azuredatabricks.net`, and `*.databricksapps.com` to Azure DNS at **168.63.129.16** | **Cluster terminates after 10–15 minutes** with *Control Plane Request Failure*: the back-end endpoint or DNS is wrong. The event log names the failed health check, e.g. `X_NHC_CONTROL_PLANE_HTTP_ERROR`. |
| The browser auth record uses the documented `pl-auth` format. Check it and the workspace FQDN against the deployed endpoints' DNS configuration. | Manual A records need the **workspace URL**, the regional **browser auth record** in the private zone, and any custom account URL | **The name resolves, but to a public IP**: the zone isn't linked where the query is answered, or the record is missing, so Azure DNS fell back to public recursion |
| Regional browser auth DNS must resolve to the deployed `browser_authentication` endpoint for private UI login | Some regions have **several control plane instances** for SSO and need several records | **Browser login loops or fails only on the private path**: missing `browser_authentication` endpoint or `pl-auth` record |
| **Link the zone to the VNet where Azure DNS answers the query.** Compute in the workspace VNet must resolve the workspace URL to the **back-end endpoint IP**, not a public one. | Test with **`nslookup`** from a cluster, or from a VM in the VNet when clusters can't start. The answer must be the private endpoint IP. | **Works from the office, fails from the branch**: the branch resolver isn't forwarding the private zone |

### Key takeaways

- Private Link needs Premium, VNet injection, and SCC for anything touching the classic compute plane.
- Four sub-resources: `databricks_ui_api` (front-end and back-end), `browser_authentication`, `general_access`, `service_direct`.
- Production best practice: a dedicated private web auth workspace per region hosts `browser_authentication`. Hosting it on an existing workspace is the non-production alternative.
- Back-end requires `requiredNsgRules = NoAzureDatabricksRules`. Complete isolation adds `publicNetworkAccess = Disabled`.
- Verify the workspace and regional browser auth DNS against the actual endpoint DNS configuration.

### Course vs docs

- **Matches the docs** (Private Link pages updated Oct to Nov 2026): the prerequisites (Premium-only for serverless), the scenario table, dedicated web auth workspace settings and naming, the Delete lock, "web login fails for all other workspaces" if it's deleted, all subnet sizes, the hub-spoke requirement, one back-end endpoint set per VNet and region, the PE subnet NSG ports (only if network policies are on), `*.databricksapps.com`, the 10–15 minute *Control Plane Request Failure*, and "keep public access on while testing DNS".
- **"Standard" and "simplified" are gone from the docs.** They now say *dedicated private web auth workspace* and *alternative configuration*. Expect older exam material to use the old names.
- **`general_access` is Beta** for both workspace and account-level private access, per the docs. The lesson's "workspace access needs a preview toggle" isn't stated. Custom URLs are Public Preview.
- **The `pl-auth` record format is inconsistent in the docs.** One page says `pl-auth.<region>`, another says `<region>.pl-auth` (e.g. `westus.pl-auth`). The lesson's advice applies: check the record against the deployed endpoint's DNS configuration, don't type it from memory.
- **Not found on the cited pages:** the `X_NHC_CONTROL_PLANE_HTTP_ERROR` event code, the GA labels for `databricks_ui_api` and `browser_authentication` (no status shown, which usually means GA), and the claim that IP access lists aren't evaluated when public access is Disabled.
- **NAT gateway:** the docs say to set "Deploy with NAT Gateway" to **No** for a new back-end workspace, which matches the lesson's "don't deploy the managed NAT gateway".
- Consistent with [S1 1.2](S1-workspace-administration.md#12-workspace-types-and-tiers): serverless workspaces support front-end Private Link but not back-end (they have no classic compute plane).

### Official references (from the lesson, checked 2026-10-27)

- [Private Link concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts)
- [Configure classic (back-end) Private Link](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/private-link-standard)
- [Configure front-end private connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect)
- [Front-end private connectivity for the account](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect-account)

### ⚡ Quick review

- [ ] Which three prerequisites does classic Private Link need? Which scenario needs only Premium?
- [ ] Name the 4 sub-resources and what each is for. Which one serves both front-end and back-end?
- [ ] Why does `browser_authentication` force a design decision? Describe the dedicated web auth workspace.
- [ ] What happens if the workspace hosting `browser_authentication` is deleted?
- [ ] Subnet sizes: transit PE subnet, web auth workspace subnets, back-end PE subnet
- [ ] Fill in the scenario table: public access and `requiredNsgRules` for front-end only, back-end only, complete isolation
- [ ] How do IP access lists interact with Private Link traffic?
- [ ] How do you avoid the classic lockout?
- [ ] Private DNS zone name, and the 3 custom DNS conditional forwarders
- [ ] Symptom → cause: cluster dies after 10–15 min; name resolves to a public IP; login loops only on the private path; works in office but not branch

---

<!-- Next: 3.4 Serverless Networking with NCCs -->

