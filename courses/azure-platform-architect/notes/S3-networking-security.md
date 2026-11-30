# S3: Azure Databricks Networking and Security Fundamentals

Course: [Azure Databricks Platform Architect](https://customer-academy.databricks.com/learn/courses/7541/azure-databricks-platform-architect) (Databricks Academy)

Overlap with S1: the managed resource group, its deny assignment, and the auto-created NAT gateway are in [S1 1.1](S1-workspace-administration.md#11-azure-databricks-service-architecture). The workspace ARM parameters (`customVirtualNetworkId`, `enableNoPublicIp`, `vnetAddressPrefix`), the Networking tab, and what can change after creation are in [S1 1.3 Deploying Workspaces](S1-workspace-administration.md#13-deploying-workspaces). Storage firewall traversal and NCC private endpoints first came up in [S2 2.4](S2-cloud-integrations.md#24-storage-and-key-vault-integration). The notes below cover what this section adds.

<!-- index:start -->
**Contents**

- [3.1 Managed VNet vs VNet Injection](#31-managed-vnet-vs-vnet-injection)
  - [A. Network models: a creation-time decision](#a-network-models-a-creation-time-decision-%EF%B8%8F)
  - [B. VNet injection requirements and sizing](#b-vnet-injection-requirements-and-sizing-%EF%B8%8F)
  - [C. Secure cluster connectivity and the auto-managed NSG](#c-secure-cluster-connectivity-and-the-auto-managed-nsg-%EF%B8%8F)
  - [D. Explicit egress: default outbound access is gone](#d-explicit-egress-default-outbound-access-is-gone-%EF%B8%8F)
  - [Quick review](#-quick-review)
- [3.2 Egress Control with UDRs and Firewalls](#32-egress-control-with-udrs-and-firewalls)
  - [A. Hub-and-spoke inspection](#a-hub-and-spoke-inspection-%EF%B8%8F)
  - [B. The UDR contract](#b-the-udr-contract-%EF%B8%8F)
  - [C. Firewall rules, DNS, and the legacy metastore](#c-firewall-rules-dns-and-the-legacy-metastore-%EF%B8%8F)
  - [D. The layered exfiltration defense](#d-the-layered-exfiltration-defense-%EF%B8%8F)
  - [Quick review](#-quick-review-1)
- [3.3 Azure Private Link](#33-azure-private-link)
  - [A. Requirements and sub-resources](#a-requirements-and-sub-resources-%EF%B8%8F)
  - [B. Choosing the deployment shape](#b-choosing-the-deployment-shape-%EF%B8%8F)
  - [C. Back-end, front-end, and locking public access](#c-back-end-front-end-and-locking-public-access-%EF%B8%8F)
  - [D. DNS and troubleshooting](#d-dns-and-troubleshooting-%EF%B8%8F)
  - [Quick review](#-quick-review-2)
- [3.4 Serverless Networking with NCCs](#34-serverless-networking-with-nccs)
  - [A. Network connectivity configurations](#a-network-connectivity-configurations-%EF%B8%8F)
  - [B. Private endpoint rules](#b-private-endpoint-rules-%EF%B8%8F)
  - [C. The storage firewall migration](#c-the-storage-firewall-migration-%EF%B8%8F)
  - [D. Serverless egress network policies](#d-serverless-egress-network-policies-%EF%B8%8F)
  - [Quick review](#-quick-review-3)
- [3.5 Customer-Managed Keys](#35-customer-managed-keys)
  - [A. Key scopes and the Key Vault family](#a-key-scopes-and-the-key-vault-family-%EF%B8%8F)
  - [B. Wiring the Key Vault](#b-wiring-the-key-vault-%EF%B8%8F)
  - [C. Rotation and revocation](#c-rotation-and-revocation-%EF%B8%8F)
  - [Quick review](#-quick-review-4)
- [3.6 Perimeter and Compliance](#36-perimeter-and-compliance)
  - [A. IP access lists and public network access](#a-ip-access-lists-and-public-network-access-%EF%B8%8F)
  - [B. The Enhanced Security and Compliance add-on](#b-the-enhanced-security-and-compliance-add-on-%EF%B8%8F)
  - [C. Living with CSP](#c-living-with-csp-%EF%B8%8F)
  - [D. Evidence and Azure Policy](#d-evidence-and-azure-policy-%EF%B8%8F)
  - [Quick review](#-quick-review-5)

Sections: [S1 Workspace administration](S1-workspace-administration.md) · [S2 Cloud integrations](S2-cloud-integrations.md) · **S3 Networking and security** · [Vocabulary](../vocabulary.md)
<!-- index:end -->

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
- **Not found on the cited pages:** the `X_NHC_CONTROL_PLANE_HTTP_ERROR` event code, the GA labels for `databricks_ui_api` and `browser_authentication` (no status shown, which usually means GA). (The IP access list point is confirmed on the workspace IP access list page, see 3.6.)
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

## 3.4 Serverless Networking with NCCs

Lecture, 12 min. Theme: *the VNet tools stop at the serverless boundary.*

Objectives: attach NCCs for stable egress and private endpoint rules; meet the 2026 storage firewall migration.

Serverless compute runs in the **Databricks subscription**, so **UDRs, NSGs, VNet injection, and your hub firewall (3.1–3.3) don't apply**. The serverless answers are:
- **Network connectivity configurations (NCCs)** for *how* serverless reaches your resources
- **Private endpoint rules** for doing it privately
- A storage firewall model built on **Network Security Perimeter + a service tag**
- **Egress network policies** for *what* serverless may reach at all

### A. Network connectivity configurations ⚠️

```mermaid
flowchart LR
    subgraph DBX["Databricks subscription"]
        SC["Serverless compute<br/>SQL warehouses, jobs, notebooks,<br/>Lakeflow pipelines, model serving"]
        NCC["NCC (account-level, regional)<br/>private endpoint rules"]
        SC --> NCC
    end
    subgraph YOURS["Your subscription"]
        ADLS["ADLS Gen2<br/>group_id dfs"]
        KV["Key Vault"]
        SQL["Azure SQL Database"]
        PLS["Private Link service<br/>behind a Standard Load Balancer"]
    end
    NCC -- "private endpoint, approved in the portal" --> ADLS
    NCC --> KV
    NCC --> SQL
    NCC --> PLS
```

| Scope and limits | Default connectivity | Recommended layout |
|---|---|---|
| **Account-level, one region each.** Created under Security in the account console. | **No private endpoint:** storage is reached over **service endpoints**, everything else from **NAT IPs** | **One NCC per business unit and region** |
| Up to **20 NCCs per region** and **100 private endpoints per region** spread across them | Firewalls for non-storage resources use the published **`ip-ranges.json`**, refreshed up to **every 30 days**. New IPs are active **after 60 days**. | **Separate NCCs** for Private Link use cases and firewall use cases |
| Each NCC attaches to up to **50 workspaces** | The **legacy stable IP list is decommissioned**. Automate the allow-list refresh. | **Premium** plan and **account admin** required |
| Attach it from Workspaces → Update workspace in the account console. **Wait about 10 minutes and restart serverless services.** Once attached, an NCC can be **swapped but not removed**. | | |

### B. Private endpoint rules ⚠️

A private endpoint rule asks Databricks to create a private endpoint **from the serverless network to one of your resources**. It's dedicated to your account and reachable **only from workspaces attached to that NCC**.

| Step | What happens |
|---|---|
| 1. Add rule | In the NCC: the destination's Azure **resource ID** plus the **sub-resource (group ID)**, e.g. `dfs` or `blob` for storage, `Sql` for Cosmos DB. API fields `resource_id` and `group_id` (`domain_names` for Private Link services and Application Gateway). |
| 2. Approve | The connection shows as **Pending** on the target resource under Networking → Private endpoint connections. **An Azure owner approves it.** |
| 3. Established | State moves from `PENDING` to `ESTABLISHED`. Propagation to serverless takes **about 10 minutes, up to 24 hours**. |
| Lifecycle | Rules in `REJECTED`, `DISCONNECTED`, or `PENDING` for **14 days** become `EXPIRED`. **Azure bills each rule per hour it exists, regardless of state.** |

More details (expandable in the lesson):

- **Supported targets** (about 20 on the Azure list):
  - Storage (`blob`, `dfs`, `web`), Key Vault, Azure SQL Database and Managed Instance, Cosmos DB (`Sql` or `MongoDB`), Database for PostgreSQL and MySQL
  - Event Hubs, Event Grid, Service Bus, Cache for Redis and Managed Redis
  - AI Search, AI Services, API Management, App Service, Application Gateway v2 (REST API only)
  - Plus anything behind a **Standard Load Balancer** through a **Private Link service**
- **Workspace root storage needs two rules**, one for `blob` and one for `dfs`. Model serving needs `blob`. SecureConnect needs both.
- **Private Link service rules** support up to 100 domain names each. DNS chasing and redirects aren't supported.
- **Products covered:** SQL warehouses, jobs, notebooks, Lakeflow pipelines, and model serving endpoints.

**Serverless networking charges, billed by Azure:**

| Connection type | Billed |
|---|---|
| Private connectivity per GB | **Waived until further notice** |
| Private connectivity per hour | Yes |
| Public connectivity per GB (NAT gateway pricing) | Yes |
| Data transfer per GB | Yes |
| Traffic over service endpoints to an NSP-protected storage account | **No data processing charge** |

### C. The storage firewall migration ⚠️

> **Serverless subnet-ID allow-lists no longer work.** A storage account that allow-lists the Azure Databricks serverless **subnet IDs** (the old NCC default-rule approach) can't connect anymore: serverless gets **`403 Forbidden`**. The fix is to associate the account with an Azure **Network Security Perimeter (NSP)** and allow the **`AzureDatabricksServerless`** service tag. **Since April 7, 2026**, configuring service endpoints itself requires an NSP. Databricks is onboarding workspace storage accounts that have firewalls to an NSP of its own, which it expects to finish by the end of 2026.

| The target state for regional storage | Or go private | Symptoms of getting it wrong |
|---|---|---|
| Associate the storage account with an NSP | An NCC private endpoint rule with `group_id = dfs` (and `blob` where needed) removes the public path entirely | `PERMISSION_DENIED`, or *Request for user delegation key is not authorized*, when the account is **Secured by perimeter** instead of *Enabled from selected networks* |
| Inbound rule allowing the **regional** service tag, e.g. `AzureDatabricksServerless.AustraliaEast` | The storage firewall can then deny everything else | `403 Forbidden` from serverless after the deadline, when subnet IDs are still the only allow-list |
| Keep the NSP in **Transition** mode and the account on **Enabled from selected networks** | Private connectivity per hour is billed; per GB is waived | **Classic compute is also affected**: the firewall configuration applies to both compute planes |
| Add the **paired secondary region** tag where Databricks uses one (same idea as 3.2 B) | | |

This is the serverless half of the storage firewall table in [S2 2.4 B](S2-cloud-integrations.md#24-storage-and-key-vault-integration). The classic half is the access connector as a trusted service or resource instance rule.

### D. Serverless egress network policies ⚠️

Network policies govern **what serverless compute may reach**.
- Every account has a **default policy** that applies to any workspace without an explicit assignment. It can be **edited but not deleted**.
- **Each workspace links to exactly one policy.**

| Full access | Restricted access | Dry-run mode |
|---|---|---|
| Allow all destinations. The default posture, right for sandboxes. | Only **UC external locations in the region**, **listed FQDNs and Azure storage accounts**, and the workspace's own APIs. Workspace storage, essential system tables, and sample data are implicit. Up to **2,500 destinations**, with **100 storage accounts and 100 FQDNs** per policy. | Violations are **logged but not blocked**. Scoped to Databricks SQL, model serving, or all products. The safe rollout path. Switching modes needs a **restart** and can take up to 24 hours. |

> **Evidence in system tables.** Denials land in **`system.access.outbound_network`** with `access_type` of **`DROP`** (enforced) or **`DRY_RUN_DENIAL`** (dry run). The loop: **dry-run → read the table → extend the allow-list → enforce.** Ingress denials from context-based ingress policies land in `system.access.inbound_network`.

More details (expandable in the lesson):

- **Where:** account console → Security → Context-based ingress and egress control. Assign per workspace under Network Policy. API `/api/2.0/accounts/{account-id}/network-policies`, CLI `databricks account network-policies`, Terraform `databricks_account_network_policy`.
- **Products:** notebooks, workflows, SQL warehouses, Lakeflow pipelines, model serving, data quality monitoring, and Databricks Apps (limited support). Private endpoint traffic is also subject to the policy.
- **FQDN nuance:** the filter allows every domain that **shares the destination's IP address**. Provisioned-throughput model serving endpoints don't support granular FQDN filtering.
- **Block lists** (explicitly blocked internet destinations) are **Public Preview and API-only**. The policy feature itself is GA, requires **Premium**, and in Azure China works only in **China North 3**.
- **Restricted mode side effects:**
  - The bundles UI in the workspace needs `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`, `checkpoint-api.hashicorp.com`, `releases.hashicorp.com`, and `registry.terraform.io` on the allow-list.
  - A model serving container build fails when PyPI or conda-forge is blocked. Look for `network_source_type = ML Build` in the denial log.

**Classic vs serverless at a glance** (ties 3.1–3.4 together):

| Control | Classic compute (your VNet) | Serverless compute (Databricks subscription) |
|---|---|---|
| Restrict egress | UDR `0.0.0.0/0` → **hub firewall** with FQDN app rules (3.2) | **Network policy**: Restricted, with an allow-list |
| Private path to your resources | Private endpoints in **your VNet** | **NCC private endpoint rules** |
| Reach a firewalled storage account | Access connector as trusted service / resource instance rule, or service endpoint / private endpoint | **NSP + `AzureDatabricksServerless` tag**, or an NCC private endpoint |
| Private path to the control plane | **Back-end Private Link** (3.3) | Not needed: serverless already runs next to the control plane |
| Evidence | Firewall logs, NSG flow logs | `system.access.outbound_network` |

### Key takeaways

- NCCs are account-level regional objects: 20 per region, 100 private endpoints per region, 50 workspaces each.
- Private endpoint rules need a resource ID and group ID, plus portal approval. They cover about 20 Azure resource types plus Private Link services.
- Storage firewalls: subnet-ID allow-lists no longer work. A Network Security Perimeter plus the `AzureDatabricksServerless` service tag is the supported path.
- Non-storage firewalls use the published `ip-ranges.json`. The legacy stable IP list is gone.
- Network policies: Full vs Restricted, rolled out through dry-run with `system.access.outbound_network` as evidence.

### Course vs docs

- **Matches the docs** (serverless pages updated Oct to Nov 2026):
  - NCC scope and the 20 / 100 / 50 limits, attach then wait 10 minutes and restart, Premium plus account admin
  - Default connectivity (service endpoints and NAT IPs), the 30-day refresh and 60-day activation of `ip-ranges.json`, and the decommissioned stable IP list
  - The private endpoint rule lifecycle (PENDING → ESTABLISHED, 14 days → EXPIRED, billed per hour), the target list (the docs also list Fabric workspaces), and blob for model serving, both for SecureConnect
  - The charges table, the 403 on subnet allow-lists, NSP + `AzureDatabricksServerless`, April 7, 2026, Transition mode, and the *Secured by perimeter* symptoms
  - Everything about network policies: default policy, limits, dry-run scopes, `DROP` / `DRY_RUN_DENIAL`, API/CLI/Terraform, FQDN shared-IP behavior, block lists Public Preview, China North 3, and the bundles and ML Build side effects
- **Not found on the cited pages:**
  - "Swapped but not removed" for an attached NCC
  - The `ip-ranges.json` Public Preview label
  - "Workspace root storage needs blob and dfs"
  - 100 domain names per Private Link service rule (the 100 limit the docs show is for policy FQDNs)
  - Databricks onboarding workspace storage to its own NSP by end of 2026
  - An explicit GA label for the policy feature (the index says features are GA unless marked otherwise)
- **The 24-hour figure for switching policy modes** applies to notebooks using Spark, per the docs. The lesson applies it generally.
- **My earlier gap from 3.2 is now answered:** the hub firewall doesn't touch serverless. Its egress is controlled by network policies, and its private access by NCCs.

### Official references (from the lesson, checked 2026-10-27)

- [Serverless network security](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/)
- [Serverless private connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link)
- [Manage private endpoint rules](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-private-endpoint-rules)
- [Configure a firewall for serverless compute access](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-firewall-config)
- [Network policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/network-policies)
- [Manage network policies](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-network-policies)
- [Serverless networking cost management](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/cost-management)
- [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits)
- [Azure subscription service limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [Resources without a resource group limit](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resources-without-resource-group-limit)
- [Create a workspace](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/create-workspace)

### ⚡ Quick review

- [ ] Why don't UDRs, NSGs, and the hub firewall apply to serverless? What replaces each?
- [ ] NCC scope and the three limits (per region, private endpoints, workspaces)
- [ ] How do you attach an NCC, and what must you do afterwards?
- [ ] Default serverless connectivity with no private endpoint: storage vs everything else
- [ ] `ip-ranges.json`: refresh cadence and activation delay. What happened to the stable IP list?
- [ ] The 3 steps of a private endpoint rule. Who approves it? When does a rule expire, and when is it billed?
- [ ] Which group IDs does workspace root storage need? Model serving?
- [ ] Which serverless networking charge is waived?
- [ ] A storage account allow-lists serverless subnet IDs and now returns 403: two fixes
- [ ] NSP mode and account setting for the target state. What do you see if the account is *Secured by perimeter*?
- [ ] Full vs Restricted: what does Restricted allow implicitly? Limits per policy?
- [ ] How do you roll out a Restricted policy safely, and where do you read the evidence?
- [ ] Why might a model serving build fail under Restricted mode?

---

## 3.5 Customer-Managed Keys

Lecture, 12 min. Theme: *holding the revocation power.*

Objective: apply the three CMK scopes from Key Vault or Managed HSM.

Customer-managed keys (CMK) let a regulated organization **hold the power to revoke access** to its Databricks data. On Azure there are three scopes. Each one connects to Key Vault (or Managed HSM) in its own way, with its own rotation and revocation behavior. Serverless workspaces reduce this to a single key.

Overlap: the CMK ARM parameters are in [S1 1.3 B](S1-workspace-administration.md#13-deploying-workspaces). The AzureDatabricks app ID as the Key Vault grantee is in [S2 2.1](S2-cloud-integrations.md#21-microsoft-entra-id-native-integration). "No built-in Azure Policy for CMK" is in [S2 2.6](S2-cloud-integrations.md#26-monitoring-policy-and-cost-integrations).

### A. Key scopes and the Key Vault family ⚠️

By default, Azure Databricks manages the keys that encrypt notebooks, secrets, cluster disks, and the workspace storage account. CMK puts **your** key from **Azure Key Vault** or **Azure Key Vault Managed HSM** underneath that encryption, in **three independent scopes**. **All three require Premium.**

| Managed services | Managed disks | Workspace storage (DBFS root) |
|---|---|---|
| **Control plane** data | **Compute plane** | **Workspace storage** |
| Notebook source and interactive results, secrets, SQL queries and query history, Git credentials, AI/BI dashboards (**created after November 1, 2024**), Genie Agents (**after April 10, 2025**), AI Search indexes, Lakebase Autoscaling project data, model serving images | **Temporary data disks** of classic compute VMs (**not OS disks**) | The managed RG storage account: DBFS root, FileStore, job and SQL results, MLflow models, notebook revisions |
| ARM `encryption.entities.managedServices`: key vault URI, key name, and a **specific key version** | A **disk encryption set** is created in the managed RG. ARM `encryption.entities.managedDisk` with `rotationToLatestKeyVersionEnabled`. | Configured on the storage account (portal Encryption blade, `prepareEncryption` parameter) |
| Applies to classic and serverless | **Classic compute only** | **Not DBFS mounts**, which encrypt with their own storage |

> **Serverless workspaces need only the managed services key.** In a serverless workspace, storage is a managed service, so the managed services key also encrypts the workspace catalog and root storage. The DBFS root and managed disk keys don't apply: the ARM schema rejects `prepareEncryption`, `requireInfrastructureEncryption`, and managed disk encryption in serverless compute mode. The CMK overview also lists a **fourth feature: CMK for Unity Catalog**, for catalogs on default storage.

### B. Wiring the Key Vault ⚠️

| Scope | Who needs access to the key | Grant |
|---|---|---|
| Managed services | The **AzureDatabricks** enterprise app (`2ff814a6-3304-4ab8-85cb-cd0e6f879c1d`). The portal and PowerShell flows also give the workspace storage account's managed identity the same role. | RBAC role **Key Vault Crypto Service Encryption User**, or access policy key permissions **`get`, `wrapKey`, `unwrapKey`** |
| Managed disks | The **system-assigned identity of the disk encryption set** in the managed RG | Same role or permissions. A missing grant shows up as **`Cloud Provider Launch Failure: KeyVaultAccessForbidden`**. |
| Workspace storage | The **managed identity created on the workspace storage account** | Same role. The portal adds an access policy automatically when the vault uses the policy model. |

More details (expandable in the lesson):

- **Vault requirements:**
  - The vault must be in the **same Entra tenant** as the workspace. Managed disks and workspace storage also need the **same region**.
  - Create the vault with **purge protection**.
  - Key Vault soft-delete retention defaults to **90 days** and is configurable from **7 to 90 days** at vault creation. It can't be changed afterwards.
- **Key types:** RSA software or HSM keys. Auto-rotation for managed disks supports RSA **2048, 3072, and 4096**. Managed disk CMK is **unsupported on FedRAMP** workspaces.
- **Key version:** managed services and managed disks reference a **specific key version** in ARM. Workspace storage accepts a **versionless** key identifier (the latest version is used), but the Databricks portal procedure still asks you to re-save the identifier after a rotation.
- **Timing:** managed services and disk keys can be added **at creation or later**. **Existing data isn't re-encrypted.** Double encryption is creation-only (below). **Terminate all compute** before enabling managed disk CMK.

### C. Rotation and revocation ⚠️

| Rotation | Revocation | One-way doors |
|---|---|---|
| **Managed services:** update the workspace with the new key or version, and **keep the old key available for 24 hours** | **Managed services:** after the cache interval, reads and writes of protected data fail. **Delete the key and workspace login fails** and notebooks become unreadable. | **Managed services and managed disk CMK can't be disabled** once enabled |
| **Managed disks:** set `rotationToLatestKeyVersionEnabled` and the disk encryption set follows new versions. Otherwise update manually and keep the old key until the update completes. | **Managed disks:** **compute stops working**. The rest of the workspace is unaffected. | **Double encryption** (`requireInfrastructureEncryption`) **must be chosen at workspace creation**: data is encrypted twice, with two algorithms and two keys |
| **Workspace storage:** re-save the key identifier on the workspace's Encryption page after any rotation (new versions of the same key included). Azure Storage itself picks up a new version of a versionless identifier within a day. | **Workspace storage:** DBFS root data is **inaccessible until the key is recovered** | Change-control every key operation and **alert on Key Vault access policy edits** |

> **Where CMK shows up in system tables.** With managed services CMK enabled, the **query history** system table encrypts `statement_text` and `error_message` by default. That matters for security teams that read those columns.

**Which scope, which symptom** (quick map):

| You revoke or break access to... | What breaks |
|---|---|
| Managed services key | Notebooks, secrets, queries, login (control plane data) |
| Managed disk key | Classic clusters can't launch or keep running (`KeyVaultAccessForbidden`) |
| Workspace storage key | DBFS root: FileStore, job results, MLflow models, notebook revisions |

### Key takeaways

- Three scopes: managed services (control plane), managed disks (classic VM data disks), workspace storage (DBFS root). Premium required.
- Key Vault or Managed HSM in the same tenant, with purge protection on. Grant Key Vault Crypto Service Encryption User to the right identity for each scope.
- Serverless workspaces need only the managed services key.
- Rotation keeps the old key available. Revocation is both the feature and the hazard.
- Managed services and disk CMK can't be disabled. Double encryption is creation-time only.

### Course vs docs

- **Matches the docs** (CMK pages updated Sep to Nov 2026):
  - the covered data list with the November 1, 2024 and April 10, 2025 cutoffs, and the ARM properties and specific-version rule
  - data disks not OS disks, the disk encryption set and its identity, `KeyVaultAccessForbidden`, and classic-only disks
  - DBFS root contents and no mounts, `get` / `wrapKey` / `unwrapKey`, RSA sizes, FedRAMP
  - add later with no re-encryption, terminate compute first, keep the old key for 24 hours, the revocation effects, "can't disable", double encryption at creation only, and the query history columns
- **Four features, not three.** The docs count four CMK features: managed services, managed disks, DBFS root, and **Unity Catalog**. The lesson mentions the fourth only in a side note.
- **"Serverless needs only the managed services key" needs care.** That's about **serverless workspaces** (consistent with [S1 1.2](S1-workspace-administration.md#12-workspace-types-and-tiers)). In a classic/hybrid workspace, **serverless SQL** results still sit on DBFS root, and the docs say the DBFS root CMK applies to them. I couldn't find the "ARM rejects these parameters in serverless mode" detail on the cited pages.
- **Purge protection:** the lesson says *required*. The docs' examples enable it, and the DBFS portal flow turns on soft delete and purge protection automatically. Treat it as required in practice.
- **Soft-delete 7–90 days** comes from the general Key Vault soft-delete page (cited), not the Databricks pages. The managed services page talks about recovering a deleted key within 30 days.
- **Workspace storage rotation:** I couldn't find "Azure Storage picks up a new version within a day" on the Databricks pages. They tell you to update the key identifier and save after regenerating. Do that.
- **`prepareEncryption`** isn't named on these pages but is in the ARM template reference (and in S1 1.3).

### Official references (from the lesson, checked 2026-10-27)

- [Customer-managed keys for encryption](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys)
- [CMK for managed services](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/)
- [Configure CMK for managed services](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-services-azure/customer-managed-key-managed-services-azure)
- [CMK for managed disks](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure)
- [CMK for DBFS root](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/)
- [Double encryption for DBFS root](https://learn.microsoft.com/en-us/azure/databricks/security/keys/double-encryption)
- [Key Vault soft-delete overview](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview)
- [Configure DBFS root CMK in the portal](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys-dbfs/cmk-dbfs-azure-portal)
- [Azure Storage CMK overview](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview)

### ⚡ Quick review

- [ ] The three CMK scopes: what each encrypts, and which plane it belongs to. What's the fourth CMK feature?
- [ ] Which scopes apply to a serverless workspace? Why?
- [ ] For each scope, which identity needs the key? Which role or access policy permissions?
- [ ] Clusters fail with `KeyVaultAccessForbidden`: which scope and which identity?
- [ ] Vault requirements: tenant, region, purge protection, soft-delete window
- [ ] Which scopes need a specific key version? Which accepts versionless?
- [ ] Does adding CMK later re-encrypt existing data? What must you do before enabling disk CMK?
- [ ] Rotation rule for managed services. What does `rotationToLatestKeyVersionEnabled` do?
- [ ] What breaks when you revoke each key?
- [ ] Which CMK settings can't be undone, and which can only be chosen at creation?
- [ ] What changes in the query history system table with managed services CMK?

---

## 3.6 Perimeter and Compliance

Lecture, 12 min. Theme: *who may reach the workspace, and how it's hardened and evidenced.*

Objectives: compose IP access lists with Private Link; position the compliance security profile on Azure.

The last controls are the **perimeter** (who may reach the workspace, and from where) and the **compliance profile** (how the workspace is hardened and evidenced for regulated standards).

### A. IP access lists and public network access ⚠️

| Workspace IP access lists | Account console IP access lists | Context-based ingress control (GA) |
|---|---|---|
| **Premium**, **IPv4 only**. Enable with `enableIpAccessLists`, then manage ALLOW and BLOCK lists. | Same model for `accounts.azuredatabricks.net`, also 1,000 values | Policies on **identity, source, and access type** (what they can reach). Evaluated **with** IP access lists using **logical AND**. |
| **Block lists win, then allow lists.** With no allow list, everything is allowed. | **Serverless requests to account APIs come from Databricks addresses** you can't allow-list, so they need an account-level exemption | Databricks recommends it as the **single policy engine** instead of maintaining both |
| Up to **1,000 IP or CIDR values** across all lists. A change that would lock out the caller is rejected. | **Not supported** with Azure management groups, Azure Government, or Azure China (Mooncake) | Denials and dry-run denials are recorded in **`system.access.inbound_network`** |
| **With SCC, the compute plane's public egress IPs must be on the allow list**, or use back-end Private Link. Otherwise clusters can't launch. | | Not available in West India or (most) Azure China regions. IP access lists are the fallback there. |

> **Composing with Private Link.** IP access lists only see **public** IP addresses.
> - With `publicNetworkAccess = Enabled`, they filter public requests, while Private Link traffic passes on private IPs.
> - With `publicNetworkAccess = Disabled`, all public ingress is blocked and the lists **aren't evaluated at all**.
>
> The **regulated pattern** is front-end Private Link with public access disabled. The **hybrid pattern** is Private Link plus public access constrained by lists and ingress policies. (Same point as [3.3 C](#33-azure-private-link).)

The SCC + IP access list trap: once you turn on an allow list, classic clusters also call the control plane from their **NAT gateway / firewall egress IP**. Add that IP, or use back-end Private Link so the traffic doesn't arrive as public.

### B. The Enhanced Security and Compliance add-on ⚠️

Three features ship under one **Premium-plan add-on**. **Enabling any one of them starts the add-on charge.**

| Compliance security profile (CSP) | Enhanced security monitoring (ESM) | Automatic cluster update (ACU) |
|---|---|---|
| **CIS Level 1 hardened image**, automatic cluster updates, ESM agents, **TLS 1.2+ everywhere** including the metastore | **Ubuntu CIS Level 1 image** with **file integrity monitoring, antivirus and malware detection, and vulnerability scanning** | Default window: **first Sunday of the month at 01:00 UTC**, configurable monthly or twice-monthly |
| Only VM types that support **Azure Virtual Network encryption** are allowed. VNet encryption itself becomes mandatory on existing CSP workspaces too (date: see Course vs docs). | Findings flow to the **audit log system table**, and reports go to workspace admins | Applies to classic all-purpose and jobs compute, pools, and classic SQL warehouses. **Not serverless.** |
| **Partner-powered AI features** are affected. Some Genie and Genie Code agentic features stay unavailable unless an admin enables the setting. With it off, Databricks-hosted Genie Code models are available only under the HIPAA standard ([S2 2.5](S2-cloud-integrations.md#25-integrating-azure-services)). | **Classic compute only.** Agents **can't be disabled.** | **Permanently on** wherever CSP is enabled |

**CSP standards on Azure:** C5, CCCS Medium (Protected B), **HIPAA**, **HITRUST**, **IRAP**, ISMAP, K-FSI, **PCI-DSS**, TISAX, UK Cyber Essentials Plus. **No FedRAMP** in the Azure CSP list.

> **CSP is a requirement for regulated data, not an option.** Since **September 1, 2026**, CSP has been required to process data protected under HIPAA, HITRUST, and IRAP. The current docs list it as required for **every** standard above. HIPAA controls also demand **managed services CMK** (3.5) or storing interactive notebook results in the customer account, and only the VM types CSP supports.

**CSP is one control, not the whole compliance posture.** Pair it with:
- **Fine-grained data controls in Unity Catalog:** row filters and column masks on individual tables. **ABAC** policies apply the same row filter and column mask rules at catalog, schema, or metastore scope (Beta) wherever governed tags match, including masks keyed on identity attributes such as `department` (Beta, S2 2.2).
- **Governed tags:** account-level tag keys with allowed values and ASSIGN permissions. They feed ABAC and give an auditor classification evidence. **Data Classification** applies the `class.*` system tags to sensitive columns automatically.
- **Data exfiltration controls** from the *Security Best Practices for Azure Databricks* paper (v2.3, June 2026, on the Security and Trust Center). That means your own VNet plus the 3.1–3.4 controls: firewall, Private Link, IP access lists and ingress policies, the serverless firewall and storage firewalls. Add the in-workspace exfiltration settings (downloads, exports, notebook results), workspace isolation into separate networks, and Unity Catalog as the data broker.
- **The evidence:** the Databricks **Security and Trust Center** compliance page (databricks.com/trust/compliance) lists certifications and attestations, plus the self-service due-diligence package. The **SOC 2 Type II** report and the Enterprise Security Guide are available through your account team.

### C. Living with CSP ⚠️

> **Irreversibility.** Enabling CSP or adding a compliance standard is meant to be **permanent**. A workspace that has **processed regulated data can't have the profile or a standard removed**. Reverting means **deleting and recreating the workspace**. A workspace that never processed regulated data can ask support to disable it. The **account-level defaults** (`csp-enablement-account` and `esm-enablement-account` in the account settings CLI) enforce the posture on every **new** workspace, which is the right setting for a regulated organization.

**Configuring it** (expandable in the lesson):

| Tool | How |
|---|---|
| ARM / Bicep | The `enhancedSecurityCompliance` block: `complianceSecurityProfile.value`, `complianceSecurityProfile.complianceStandards` (`HIPAA`, `PCI_DSS`, `HITRUST`, `IRAP_PROTECTED`, `UK_CYBER_ESSENTIALS_PLUS`, `CANADA_PROTECTED_B`, or `NONE` for hardening without a standard), `enhancedSecurityMonitoring.value`, `automaticClusterUpdate.value`. **With CSP enabled, the template must set the last two to `Enabled` explicitly.** |
| Azure CLI | `az databricks workspace create ... --enable-compliance-security-profile --compliance-standards='["HIPAA"]' --enable-enhanced-security-monitoring --enable-automatic-cluster-update` |
| Terraform | The azurerm `enhanced_security_compliance` block (provider 4.73.0+) accepts HIPAA, PCI_DSS, HITRUST, IRAP_PROTECTED, CYBER_ESSENTIAL_PLUS, CANADA_PROTECTED_B, ISMAP, K_FSI, GERMANY_C5, GERMANY_TISAX, plus FedRAMP and ITAR values that **don't apply on Azure**. It requires ESM and ACU set to `true` alongside. The Databricks Terraform page still lists only HIPAA, PCI_DSS, and NONE, so check the provider version you run. |
| Account defaults | `databricks account settings csp-enablement-account update --json '{"setting_value": {"compliance_security_profile_workspace": {"enabled": true}}}'` and the matching `esm-enablement-account update`. These shape **new workspaces only**. |

**Operational realities** (expandable in the lesson):

- **Instance narrowing:** unsupported VM types disappear from the picker. Revisit cluster policies, and plan VNet-encryption-capable VM types before the enforcement date.
- **ESM updates** can take up to **six hours** to propagate. Azure **confidential computing VMs (DC and EC series) can't run** with ESM enabled.
- **Cost:** the add-on is priced at **10% of list price** added to the workspace's Azure Databricks product spend.
- **Serverless compute isn't covered by ESM or ACU.** Its compliance posture comes from the platform.

### D. Evidence and Azure Policy ⚠️

| Databricks-side evidence | Azure Policy built-ins | The reference architecture |
|---|---|---|
| **`system.access.audit`**: every account and workspace action, with `audit_level`, `service_name`, `action_name`, `request_params`. Account-level events carry `workspace_id = 0`. | **Nine** definitions in the Azure Databricks category, including *Workspaces should use private link* (Audit), *disable public network access* (Audit, Deny), *be in a virtual network* (Audit, Deny), *Clusters should disable public IP* (Audit, Deny), *be Premium SKU* (Audit, Deny), *Resource logs should be enabled* (AuditIfNotExists) | Data exfiltration protection layers from 3.2: SCC, firewall, private endpoints, Unity Catalog, serverless policies |
| `system.access.outbound_network` and `system.access.inbound_network` for network policy decisions | **Three DeployIfNotExists** definitions add private endpoints, private DNS zones, and diagnostic settings to Log Analytics | Map each CSP standard's controls to those layers, and to the CMK scopes from 3.5 |
| **Deleting a workspace removes its audit events older than 14 days.** Export required `system.access.audit` rows to a governed retention store before deletion. Azure diagnostic settings alone don't archive account-level events. | **None of them checks customer-managed keys.** Audit CMK from the workspace `encryption` properties with **Resource Graph**. Assign at **management group** scope with Deny where the estate is mature. | Rehearse producing Databricks logs, Azure activity and resource logs, and **Key Vault audit** before the audit |

The Azure Policy column repeats [S2 2.6](S2-cloud-integrations.md#26-monitoring-policy-and-cost-integrations), with one addition: audit CMK with Resource Graph.

### Key takeaways

- IP access lists: Premium, 1,000 IP or CIDR values, block then allow. They only see public IPs and are skipped when public network access is disabled.
- Context-based ingress control is the recommended single policy engine. Denials land in `system.access.inbound_network`.
- The add-on bundles CSP, ESM, and ACU. CSP standards on Azure include HIPAA, HITRUST, IRAP, PCI-DSS, and six more, with no FedRAMP.
- CSP has been required for HIPAA, HITRUST, and IRAP data since September 1, 2026. VNet encryption on CSP workspaces is enforced from June 1, 2027 (the docs date. The lesson says February 1, 2027).
- Enabling CSP is permanent. Set the account-level defaults and gather evidence from system tables, Azure logs, and Key Vault.
- CSP is one control. Pair it with row filters, column masks, governed tags and ABAC, and the exfiltration controls from the Azure security best practices paper. The Trust Center compliance page holds the attestations.

### Course vs docs

- **VNet encryption date: the lesson is wrong (rechecked 2026-11-30).** The lesson says **February 1, 2027**. Every docs page that gives a date says **June 1, 2027**: the add-on page (updated 2026-11-11, "Starting June 1, 2027, Azure Databricks also requires Azure Virtual Network encryption") and What's coming (updated 2026-11-25). No Feb 1, 2027 date appears anywhere. **Use June 1, 2027.**
- **Partner-powered AI default under CSP: the docs contradict each other (rechecked).** The partner-powered AI page (updated early Nov 2026) says it's **enabled by default for workspaces without CSP** and **"For CSP workspaces, this setting is disabled by default"**. That matches the lesson. The add-on page (updated 2026-11-11) says the opposite: on CSP workspaces the setting "is enabled by default". Two out of three sources (the lesson and the dedicated feature page) say **off by default on CSP**. Go with that, but expect it to be cleaned up.
- **VM types:** the docs require VM types that support VNet encryption (GPU VMs too, though not enforced). The lesson's "CPU VM types only" is narrower than the docs.
- **ESM vulnerability scan reports** are **emailed to workspace admins**, per the docs. File integrity and antivirus findings go to the audit log system table.
- **Context-based ingress:** the docs list identity, source, and **access type** (not "endpoint"). Unavailable in West India and in Azure China regions other than China North 3. Azure Government isn't mentioned.
- **Rechecked on other pages (2026-11-30):**
  - **1,000 IP/CIDR values: partly confirmed.** The IP access list overview gives the 1,000 limit for the **account console** (all allow and block lists combined) and confirms block lists are checked first. The workspace page gives no number. The lockout-rejection rule wasn't found.
  - **September 1, 2026: confirmed.** What's coming and the September 2026 release notes say HIPAA, HITRUST, and IRAP require CSP from that date. "Required for every listed standard" is the CSP page's wording ("required to use Azure Databricks to process data regulated under:" the list).
  - **`csp-enablement-account` / `esm-enablement-account`: confirmed** in the account settings CLI reference. Both are **disabled by default** for new workspaces.
  - **14-day audit deletion: confirmed.** The audit log system table page says that after a workspace is deleted, Databricks removes that workspace's audit events older than 14 days.
  - **10% of list price: still unverified.** It's not on Learn ("usage-based upcharge"), and I couldn't open the Azure pricing page.
- **Now confirmed from 3.3:** with public access disabled, IP access lists **aren't evaluated** (workspace IP access list page). I've updated the 3.3 note.

### Official references (from the lesson, checked 2026-10-27)

- [Workspace IP access lists](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-workspace)
- [Account console IP access lists](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/ip-access-list-account)
- [Context-based ingress control](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/context-based-ingress)
- [Enhanced security and compliance add-on](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-compliance)
- [Compliance security profile](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/security-profile)
- [Enhanced security monitoring](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/enhanced-security-monitoring)
- [Automatic cluster update](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/automatic-cluster-update)
- [HIPAA compliance](https://learn.microsoft.com/en-us/azure/databricks/security/privacy/hipaa)
- [ABAC in Unity Catalog](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/)
- [Governed tags](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/)
- [Audit log system table](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/audit-logs)
- [Azure Policy built-ins](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)
- [Databricks Trust Center: compliance](https://www.databricks.com/trust/compliance)
- [Security Best Practices for Azure Databricks (PDF, June 2026)](https://www.databricks.com/sites/default/files/2026-07/jun-2026-azure-databricks-security-bestpractices-threat-model.pdf)
- [Audit log delivery](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery)
- [Audit logs reference](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs)
- [Azure Databricks pricing](https://azure.microsoft.com/en-us/pricing/details/databricks/)
- [Terraform azurerm_databricks_workspace](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/databricks_workspace)

### ⚡ Quick review

- [ ] Workspace IP access lists: tier, IP version, evaluation order, limit
- [ ] Why can turning on an allow list stop SCC clusters from launching? Two fixes.
- [ ] What happens to IP access lists when public network access is Disabled? When it's Enabled and traffic arrives over Private Link?
- [ ] Context-based ingress: dimensions, how it combines with IP access lists, where denials land
- [ ] The three features of the add-on. What starts the charge? Roughly how much?
- [ ] What does CSP change on compute (image, TLS, VM types)? Which date makes VNet encryption mandatory (docs vs lesson)?
- [ ] Name 5 CSP standards on Azure. Is FedRAMP one?
- [ ] HIPAA on Azure Databricks: what besides CSP?
- [ ] ESM: what it adds, where findings go, what it can't run with
- [ ] ACU default window. Does it cover serverless?
- [ ] Can you turn CSP off? What do account-level defaults do?
- [ ] ARM: which two settings must be explicitly Enabled with CSP?
- [ ] Why export `system.access.audit` before deleting a workspace?
- [ ] Is there an Azure Policy built-in for CMK? How do you audit it instead?

---

<!-- Next: 3.7 Demo: Azure Databricks Networking and Security Fundamentals (video) -->




