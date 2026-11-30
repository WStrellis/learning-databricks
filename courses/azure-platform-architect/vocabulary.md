# Vocabulary: Azure Databricks Platform Architect

Short definitions for terms used across the course. Each one links to the notes section where it matters most. Terms are grouped by topic. The **Acronym** column shows the short form you'll see in docs and exam questions (— means none). New terms get added as each lesson is noted.

S1 = [Workspace administration](notes/S1-workspace-administration.md), S2 = [Cloud integrations](notes/S2-cloud-integrations.md), S3 = [Networking and security](notes/S3-networking-security.md).

---

## Networking

| Acronym | Term | What it means | See |
|---|---|---|---|
| — | **168.63.129.16** | Azure's built-in DNS resolver, a fixed virtual IP inside every VNet. Custom DNS servers forward names they don't own here, and private DNS zones are only answered through it. | [3.2 C](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls), [3.3 D](notes/S3-networking-security.md#33-azure-private-link) |
| — | **Back-end Private Link** | Private Link from **clusters to the control plane**: a `databricks_ui_api` private endpoint in the workspace VNet. Needs `requiredNsgRules = NoAzureDatabricksRules`. | [3.3](notes/S3-networking-security.md#33-azure-private-link) |
| **CIDR** | **Classless Inter-Domain Routing (CIDR block)** | IP range notation, e.g. `10.0.0.0/26`. The number after `/` is the netmask: a smaller number means a bigger range. A /26 holds 64 addresses (59 usable in Azure). | [3.1 B](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| — | **Container subnet / host subnet** | The two subnets a VNet-injected workspace needs. Also called private / public. Every cluster node takes one IP in each. | [3.1 B](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| — | **Default outbound access** | Azure's old behavior of giving VMs internet access with no explicit setup. Subnets in new VNets (VNet API versions after March 31, 2026) are private by default, so you need a NAT gateway or firewall route. | [3.1 D](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| — | **Delegation (subnet)** | Handing a subnet to an Azure service so it can manage it. Databricks subnets are delegated to `Microsoft.Databricks/workspaces`, which lets Databricks apply its NSG rules. | [3.1](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| — | **ExpressRoute** | A private, dedicated circuit between your on-prem network and Azure (no public internet). Lands on a gateway in the hub VNet. Spokes reach it through peering with **Use remote gateways**. | [3.2 C](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| **FQDN** | **Fully qualified domain name** | Fully qualified domain name, e.g. `adb-123.4.azuredatabricks.net`. Firewall **application rules** filter by FQDN, which survives IP changes. | [3.2 C](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| — | **Front-end Private Link** | Private Link from **users to the workspace**: `databricks_ui_api` + `browser_authentication` endpoints in a transit (hub) VNet. | [3.3](notes/S3-networking-security.md#33-azure-private-link) |
| — | **Hub-and-spoke** | A network layout where shared services (firewall, gateways, private endpoints) live in a central **hub** VNet and each workload (workspace) gets its own **spoke** VNet peered to it. | [3.2 A](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| — | **IP access list** | A Databricks workspace or account setting that allows or blocks **public** source IPs. It can't block Private Link traffic, which arrives from private IPs. | [3.3 C](notes/S3-networking-security.md#33-azure-private-link) |
| — | **Managed VNet** | The VNet Databricks creates and locks inside the managed resource group when you don't use VNet injection. Being retired for new classic workspaces. | [3.1 A](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| **NAT** | **NAT gateway (network address translation)** | An Azure resource that gives a subnet a stable outbound public IP. It doesn't inspect traffic. Auto-created (and billed) with SCC on a managed VNet. | [3.1 C–D](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| **NCC** | **Network connectivity configuration** | An **account-level, regional** Databricks object that controls how **serverless** compute reaches your resources: stable egress and private endpoint rules. Up to 20 per region, 50 workspaces each. | [3.4](notes/S3-networking-security.md#34-serverless-networking-with-nccs), [S2 2.4](notes/S2-cloud-integrations.md#24-storage-and-key-vault-integration) |
| — | **Network policy (serverless)** | Account-level rules for **what serverless may reach**: Full or Restricted (allow-list), with a dry-run mode. Denials land in `system.access.outbound_network`. | [3.4 D](notes/S3-networking-security.md#34-serverless-networking-with-nccs) |
| **NSG** | **Network security group** | Azure's **subnet- or NIC-level allow/deny list** for traffic (source, destination, port). It filters traffic but doesn't route it, and it never makes a firewall allow anything. Databricks manages the NSG rules on its subnets. | [3.1 C](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| **NSP** | **Network security perimeter** | An Azure boundary you put around PaaS resources such as storage accounts. Serverless reaches a firewalled storage account through an NSP rule allowing the `AzureDatabricksServerless` service tag. Use **Transition** mode. | [3.4 C](notes/S3-networking-security.md#34-serverless-networking-with-nccs), [S2 2.4 B](notes/S2-cloud-integrations.md#24-storage-and-key-vault-integration) |
| **NVA** | **Network virtual appliance** | A third-party firewall or router VM used instead of Azure Firewall. UDRs point at its private IP with next hop *Virtual appliance*. | [3.2](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| **DNS** | **Private DNS zone (Domain Name System)** | An Azure DNS zone that resolves names to private IPs inside linked VNets. For Databricks: `privatelink.azuredatabricks.net`. | [3.3 D](notes/S3-networking-security.md#33-azure-private-link) |
| — | **Private endpoint** | A network interface with a **private IP in your VNet** that connects to one Azure service instance over Private Link. | [3.3](notes/S3-networking-security.md#33-azure-private-link), [3.4 B](notes/S3-networking-security.md#34-serverless-networking-with-nccs) |
| — | **Private Link** | Azure's way of reaching a service over the Microsoft backbone through a **private endpoint** instead of a public IP. For Databricks it comes in front-end, back-end, and serverless (NCC) flavors. | [3.3](notes/S3-networking-security.md#33-azure-private-link) |
| — | **Private Link sub-resource (group ID)** | Which part of a service a private endpoint connects to. Databricks: `databricks_ui_api`, `browser_authentication`, `general_access`, `service_direct`. Storage: `blob`, `dfs`. | [3.3 A](notes/S3-networking-security.md#33-azure-private-link) |
| — | **Public network access** | The workspace setting that allows or blocks access over the public internet. Set it to Disabled only after the private path and DNS are proven, to avoid locking yourself out. | [3.3 C](notes/S3-networking-security.md#33-azure-private-link) |
| — | **`requiredNsgRules`** | Workspace property: `AllRules` (default) or `NoAzureDatabricksRules` (back-end Private Link, where the private endpoint carries control plane traffic). | [3.1 C](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection), [3.3 C](notes/S3-networking-security.md#33-azure-private-link) |
| **SCC / NPIP** | **Secure cluster connectivity / No Public IP** | Also called **No Public IP**: cluster VMs get no public IPs and no inbound ports. Each cluster dials out on 443 to a relay. On by default (`enableNoPublicIp`). | [3.1 C](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| **SCC** | **SCC relay** | The control plane endpoint clusters connect out to (e.g. `tunnel.{region}.azuredatabricks.net`). Listed per region on the IP addresses and domains page. | [3.1 C](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection), [3.2 C](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| — | **Service endpoint** | A subnet setting that sends traffic to an Azure service (e.g. Storage) over the backbone, using public service IPs. Not a private IP, unlike a private endpoint. | [3.4 A](notes/S3-networking-security.md#34-serverless-networking-with-nccs) |
| — | **Service endpoint policy** | Restricts a service endpoint to specific storage accounts. Used to stop exfiltration through a broad Storage route. | [3.2 C–D](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| — | **Service tag** | A Microsoft-maintained name for a group of IP ranges, e.g. `AzureDatabricks`, `Storage.AustraliaEast`, `EventHub`, `AzureDatabricksServerless`. Used in NSGs, UDRs, and NSP rules so you don't track IPs. | [3.2 B](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| — | **Transit VNet** | The hub VNet that holds front-end private endpoints and gateways, which users' traffic passes through. | [3.3](notes/S3-networking-security.md#33-azure-private-link) |
| **UDR** | **User-defined route** | A route you add to an Azure **route table** and attach to subnets. It overrides Azure's default routes: an address prefix (CIDR or service tag) plus a next hop (Internet, Virtual appliance, gateway, VNet, None). | [3.2](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| **VNet** | **Virtual network** | Your private network in Azure, split into subnets. | [3.1](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection) |
| — | **VNet injection** | Deploying a classic workspace's clusters into **your own VNet** (two delegated subnets) so you control routing, peering, DNS, and egress. The production default. | [3.1](notes/S3-networking-security.md#31-managed-vnet-vs-vnet-injection), [S1 1.3](notes/S1-workspace-administration.md#13-deploying-workspaces) |
| — | **VNet peering** | Connecting two VNets so they route to each other privately. With *gateway transit* / *Use remote gateways*, a spoke can use the hub's ExpressRoute or VPN gateway. | [3.2 C](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |

## Platform and workspaces

| Acronym | Term | What it means | See |
|---|---|---|---|
| — | **Account console** | The account-level admin UI (accounts.azuredatabricks.net): users and groups, metastores, NCCs, network policies, workspaces. | [S1 1.4](notes/S1-workspace-administration.md#14-account-administration-on-azure) |
| — | **Classic compute plane** | Clusters that run as VMs **in your subscription** (managed VNet or VNet injection). | [S1 1.1](notes/S1-workspace-administration.md#11-azure-databricks-service-architecture) |
| — | **Control plane** | The Databricks-run backend (web app, APIs, job scheduler) in the Databricks subscription. | [S1 1.1](notes/S1-workspace-administration.md#11-azure-databricks-service-architecture) |
| **DBFS** | **Databricks File System / DBFS root** | The legacy file system layer over the workspace storage account. DBFS root and mounts are legacy: application data belongs in UC volumes and external locations ("layer 0" of exfiltration defense). | [3.2 D](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| **RG** | **Deny assignment (managed resource group)** | A system-protected Azure lock on the managed resource group. It blocks writes even for Owners, so you can't edit its NSG, VMs, or disks. | [S1 1.1](notes/S1-workspace-administration.md#11-azure-databricks-service-architecture) |
| **RG** | **Managed resource group** | The resource group Databricks creates for a classic workspace (VMs, disks, managed VNet, storage), locked by a deny assignment. | [S1 1.1](notes/S1-workspace-administration.md#11-azure-databricks-service-architecture) |
| — | **Premium tier** | The only tier for new workspaces. Required for Private Link, NCCs, network policies, and diagnostic settings. | [S1 1.2](notes/S1-workspace-administration.md#12-workspace-types-and-tiers) |
| — | **Serverless compute plane** | Compute that runs **in the Databricks subscription** (SQL warehouses, jobs, notebooks, pipelines, model serving). Your VNet tools don't apply. Controlled through NCCs and network policies instead. | [3.4](notes/S3-networking-security.md#34-serverless-networking-with-nccs) |
| — | **Serverless workspace** | A workspace with no classic compute, managed RG, VNet, or storage account in your subscription. It uses default storage. | [S1 1.2](notes/S1-workspace-administration.md#12-workspace-types-and-tiers) |
| — | **Workspace storage account** | The storage account in the managed RG that holds DBFS root, logs, and artifacts. | [S1 1.1](notes/S1-workspace-administration.md#11-azure-databricks-service-architecture) |

## Unity Catalog and data

| Acronym | Term | What it means | See |
|---|---|---|---|
| — | **Access connector** | An Azure resource (`Microsoft.Databricks/accessConnectors`) whose managed identity Unity Catalog uses to reach your storage. | [S1 1.5](notes/S1-workspace-administration.md#15-unity-catalog-setup-on-azure), [S2 2.4](notes/S2-cloud-integrations.md#24-storage-and-key-vault-integration) |
| — | **External location** | A UC object pairing a cloud storage path with a storage credential, so access is governed by UC grants. | [S1 1.5](notes/S1-workspace-administration.md#15-unity-catalog-setup-on-azure) |
| — | **Legacy Hive metastore** | The old per-workspace metastore (a hosted MySQL reached on port **3306**). Kept for older workspaces. Unity Catalog replaces it. | [3.2 C](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| **UC** | **Metastore (Unity Catalog)** | The **top-level UC container** for catalogs, schemas, tables, and permissions. **One per region**, assigned to the workspaces in that region. | [S1 1.5](notes/S1-workspace-administration.md#15-unity-catalog-setup-on-azure) |
| — | **Service credential** | A UC object that lets code reach Azure services (not storage) with an access connector's managed identity. | [S2 2.4 D](notes/S2-cloud-integrations.md#24-storage-and-key-vault-integration) |
| — | **Storage credential** | A UC object wrapping an identity (usually an access connector) that can read and write storage. | [S1 1.5](notes/S1-workspace-administration.md#15-unity-catalog-setup-on-azure) |
| — | **System tables** | Databricks-managed tables in the `system` catalog: audit (`system.access.audit`), billing, outbound network denials, and more. | [S2 2.6](notes/S2-cloud-integrations.md#26-monitoring-policy-and-cost-integrations) |
| **UC** | **Unity Catalog** | Databricks' governance layer: one permission model for data and AI assets across workspaces. | [S1 1.5](notes/S1-workspace-administration.md#15-unity-catalog-setup-on-azure) |

## Identity and auth

| Acronym | Term | What it means | See |
|---|---|---|---|
| **AIM** | **Automatic identity management** | Databricks reads users, groups, and service principals straight from Entra ID, with no SCIM app needed. The default for new accounts. | [S2 2.2](notes/S2-cloud-integrations.md#22-automatic-identity-management) |
| — | **Conditional Access** | Entra ID policies (MFA, device, location, sign-in frequency) applied to the AzureDatabricks app at sign-in. | [S2 2.1](notes/S2-cloud-integrations.md#21-microsoft-entra-id-native-integration) |
| — | **Entra ID (formerly Azure AD)** | Microsoft's identity service (formerly Azure AD). Azure Databricks uses it natively for sign-in. | [S2 2.1](notes/S2-cloud-integrations.md#21-microsoft-entra-id-native-integration) |
| **JIT** | **Just-in-time provisioning** | Creating a user in Databricks the first time they sign in. | [S2 2.2](notes/S2-cloud-integrations.md#22-automatic-identity-management) |
| — | **Managed identity** | An Entra identity attached to an Azure resource (VM, access connector, ADF), with no secret to manage. | [S2 2.3](notes/S2-cloud-integrations.md#23-service-principals-managed-identities-and-api-auth) |
| **M2M / U2M** | **OAuth machine-to-machine / user-to-machine** | Databricks OAuth for machine-to-machine (service principal secret) and user-to-machine (browser login) access. | [S2 2.3](notes/S2-cloud-integrations.md#23-service-principals-managed-identities-and-api-auth) |
| **PAT** | **Personal access token** | A long-lived Databricks token. Discouraged in favor of OAuth. | [S2 2.3](notes/S2-cloud-integrations.md#23-service-principals-managed-identities-and-api-auth) |
| **SCIM** | **System for Cross-domain Identity Management** | A standard protocol for syncing users and groups from an IdP. Still supported, but no longer the default since AIM. | [S2 2.2](notes/S2-cloud-integrations.md#22-automatic-identity-management) |
| — | **Service principal** | A non-human identity for automation. Either Databricks-managed or Entra-managed. | [S2 2.3](notes/S2-cloud-integrations.md#23-service-principals-managed-identities-and-api-auth) |
| — | **Token federation** | Lets Databricks accept tokens from an external IdP (e.g. GitHub Actions, Azure DevOps) without secrets. | [S2 2.3](notes/S2-cloud-integrations.md#23-service-principals-managed-identities-and-api-auth) |

## Security and encryption

| Acronym | Term | What it means | See |
|---|---|---|---|
| **CMK** | **Customer-managed key** | Encryption with **your** key from Key Vault or Managed HSM instead of a Microsoft-managed one. Three scopes: managed services, managed disks, and workspace storage (DBFS root), plus a fourth for Unity Catalog. Premium only. | [3.5](notes/S3-networking-security.md#35-customer-managed-keys) |
| — | **Disk encryption set** | An Azure resource in the managed RG that applies your CMK to classic cluster data disks. Its system-assigned identity needs the key. | [3.5 B](notes/S3-networking-security.md#35-customer-managed-keys) |
| — | **Double encryption (infrastructure encryption)** | Workspace storage encrypted twice, with two algorithms and two keys (`requireInfrastructureEncryption`). **Creation-time only.** | [3.5 C](notes/S3-networking-security.md#35-customer-managed-keys) |
| — | **Key Vault Crypto Service Encryption User** | The Azure RBAC role that lets an identity wrap and unwrap with a key. Granted to the right identity for each CMK scope. | [3.5 B](notes/S3-networking-security.md#35-customer-managed-keys) |
| **HSM** | **Managed HSM (hardware security module)** | Azure Key Vault Managed HSM: a single-tenant hardware (HSM-backed, FIPS 140 Level 3) key store. An alternative to a standard Key Vault for CMK. | [3.5 A](notes/S3-networking-security.md#35-customer-managed-keys) |
| — | **Purge protection / soft delete** | Key Vault safety settings. Soft delete keeps deleted keys for 7–90 days (set at vault creation). Purge protection stops anyone from permanently deleting them early. Required for CMK vaults. | [3.5 B](notes/S3-networking-security.md#35-customer-managed-keys) |
| — | **Data exfiltration** | Data leaving to places it shouldn't. Defended in layers: SCC + VNet injection, firewall FQDN rules, private endpoints, UC + audit, serverless network policies. | [3.2 D](notes/S3-networking-security.md#32-egress-control-with-udrs-and-firewalls) |
| — | **Key Vault-backed secret scope** | A Databricks secret scope that reads secrets from Azure Key Vault (access-policy model only). | [S2 2.4 C](notes/S2-cloud-integrations.md#24-storage-and-key-vault-integration) |
| **ACU** | **Automatic cluster update** | Part of the compliance add-on: restarts classic compute in a maintenance window (default first Sunday of the month, 01:00 UTC) to apply updates. Permanently on with CSP. | [3.6 B](notes/S3-networking-security.md#36-perimeter-and-compliance) |
| **CSP** | **Compliance security profile** | Part of the Enhanced Security and Compliance add-on: hardened CIS image, TLS 1.2+, restricted VM types. Required for regulated standards (HIPAA, PCI-DSS, HITRUST, IRAP, ...). **Permanent once regulated data is processed.** | [3.6 B–C](notes/S3-networking-security.md#36-perimeter-and-compliance) |
| — | **Context-based ingress control** | Account-level ingress policies on identity, source, and access type, evaluated together with IP access lists (logical AND). The recommended single policy engine. Denials in `system.access.inbound_network`. | [3.6 A](notes/S3-networking-security.md#36-perimeter-and-compliance) |
| — | **Enhanced Security and Compliance add-on** | A Premium add-on bundling CSP, ESM, and ACU. Enabling any one starts the charge. | [3.6 B](notes/S3-networking-security.md#36-perimeter-and-compliance) |
| **ESM** | **Enhanced security monitoring** | Part of the compliance add-on: file integrity monitoring, antivirus, and vulnerability scanning agents on classic compute. Can't be disabled per cluster. | [3.6 B](notes/S3-networking-security.md#36-perimeter-and-compliance) |
| **ABAC** | **Governed tags / attribute-based access control** | Account-level tag keys with allowed values. ABAC (attribute-based access control) policies apply row filters and column masks wherever matching tags appear. | [3.6 B](notes/S3-networking-security.md#36-perimeter-and-compliance) |
