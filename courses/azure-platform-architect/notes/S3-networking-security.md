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
- At cluster creation, each cluster opens an **outbound connection on 443** to the **SCC relay** (the lesson names `tunnel.{region}.azuredatabricks.net`, but the SCC docs page gives no hostname). That's a different address from the web app and REST API. The control plane sends admin requests back through that tunnel.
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
- **Not in the current docs:** the 10.139.0.0/16 managed VNet default (S1 1.1 has the same claim from the course) and the `tunnel.{region}.azuredatabricks.net` relay hostname. Both are probably right but I couldn't confirm them on the cited pages.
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

<!-- Next: 3.2 Egress Control with UDRs and Firewalls -->
