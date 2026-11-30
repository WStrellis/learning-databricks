# S3 quiz log

## 3.1 Managed VNet vs VNet Injection (2026-11-29)

Score: **7/7** (6/6 on 3.1, plus one Section 2 re-test). Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | ExpressRoute + FQDN-inspected egress → VNet injection with UDR to Azure Firewall | C | C | ✓ |
| 2 | 200 nodes + 20% headroom = 240 → /24 pair (251 nodes) | D | D | ✓ |
| 3 | Shared VNet with separate subnet pairs; Network Contributor or join + write (TWO) | BD | BD | ✓ |
| 4 | Order: VNet and subnets → Network Contributor on the VNet → deploy workspace → first cluster | BDAC | BDAC | ✓ |
| 5 | New VNet API after March 31, 2026 = private subnets → attach NAT gateway to both subnets | B | B | ✓ |
| 6 | SCC drops inbound 22/5557; `enableNoPublicIp` true from API 2024-05-01 (TWO) | AC | AC | ✓ |
| 7 | Re-test (S2 2.6): Sentinel federation needs public workspace access and classic compute | D | D | ✓ |

### Weak spots

- **Sentinel data lake federation limits: fixed** on this re-test (missed in the 2.6 quiz). Re-test once more in a later section to confirm.
- Still to confirm once more later: managed RG deny assignment (fixed in 2.2).
- 3.1 content: none this round.

## 3.2 Egress Control with UDRs and Firewalls (2026-11-29)

Score: **5/7** (4/6 on 3.2, plus one Section 1 re-test). Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | Storage tag scoped to Australia East → add `Storage.AustraliaSoutheast` | C | C | ✓ |
| 2 | Same route table on both subnets; `0.0.0.0/0` → Virtual appliance (TWO) | BD | BD | ✓ |
| 3 | Allow Databricks web/API through the firewall without IP churn → FQDN application rules | D | A | ✗ |
| 4 | Order: deploy firewall → route table → associate both subnets → FQDN rules + test cluster | CBAD | CBAD | ✓ |
| 5 | UC-only team wants to drop 3306 → keep what the workspace provisions | D | D | ✓ |
| 6 | Custom DNS → 168.63.129.16; Windows forwarder timeout > 4 s (TWO) | CD | CE | ✗ |
| 7 | Re-test (S1 1.1): Owner blocked by managed RG deny assignment → VNet injection | B | B | ✓ |

### Weak spots

- **Firewall vs NSG for control plane traffic (Q3).** Picked "outbound NSG rule to the AzureDatabricks tag, no firewall rule". The question was about what to allow *on Azure Firewall*. An NSG only filters at the subnet and does nothing to the firewall. Once `0.0.0.0/0` points at the firewall, anything not bypassed by a service-tag route has to be allowed there, and the lesson says to **use FQDN application rules (`*.azuredatabricks.net`, `adb-…`, `adb-dp-…`), because control plane IPs change and names don't**. Also, the AzureDatabricks outbound NSG rule already exists (auto-managed, 3.1), so "adding" it changes nothing. Re-test in the next quiz.
- **Hub firewall doesn't cover serverless (Q6 D).** UDRs, NSGs and the hub firewall only govern **classic** compute in your VNet. Serverless runs in the Databricks subscription, so its egress is controlled by **serverless network policies + NCC** (exfiltration layer 5, lesson 3.4). Re-test after 3.4.
- **Managed RG deny assignment: confirmed** (second correct re-test). Retire it.

## 3.3 Azure Private Link (2026-11-30)

Score: **5/7** (5/6 on 3.3, plus one 3.2 re-test). Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | Four workspaces in a region → dedicated web auth workspace hosts `browser_authentication` | D | D | ✓ |
| 2 | Back-end only: `NoAzureDatabricksRules`; `databricks_ui_api` in a dedicated workspace-VNet subnet (TWO) | AE | AE | ✓ |
| 3 | Order: prereqs → FE endpoints + DNS → verify from corp → disable public access | DBCA | DBCA | ✓ |
| 4 | Cluster dies ~12 min, nslookup gives public IP → link the private DNS zone | A | A | ✓ |
| 5 | Branch resolves public IP → branch resolver not forwarding the private zone | C | C | ✓ |
| 6 | `general_access` Beta, multi-region; PE subnet NSG ports (TWO) | AD | BD | ✗ |
| 7 | Re-test (3.2 Q3): firewall allow-list for Databricks web/API → FQDN application rules | A | B | ✗ |

### Weak spots

- **Firewall vs NSG for Databricks traffic: missed twice** (3.2 Q3, 3.3 Q7). Both times picked "outbound NSG rule to the AzureDatabricks tag". Mental model: an **NSG is a subnet-level allow/deny list**. It never makes the firewall allow anything. When `0.0.0.0/0` points at Azure Firewall, the **firewall** is the thing dropping traffic, so the fix has to be a **firewall rule**. Pick **application rules by FQDN** (`*.azuredatabricks.net`, `adb-…`, `adb-dp-…`) because names stay stable when IPs rotate. Alternatively, a UDR bypass with the `AzureDatabricks` service tag keeps that traffic off the firewall entirely. The outbound NSG rule to the AzureDatabricks tag already exists anyway, because Databricks manages it. Re-test next quiz with a fresh scenario.
- **IP access lists vs Private Link (Q6 A).** IP access lists only evaluate **public** requests. Private Link traffic arrives with private IPs and **can't be blocked by IP access lists**. With public access Disabled, the lists aren't evaluated at all. Re-test.
- Hub firewall doesn't cover serverless (from 3.2): still waiting for 3.4.

## 3.4 Serverless Networking with NCCs (2026-11-30)

Score: **5/7** (4/6 on 3.4, plus one 3.2/3.3 re-test). Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | Limit serverless egress when classic uses a hub firewall → Restricted network policy (dry-run first) | D | B | ✗ |
| 2 | NCC account-level regional, 50 workspaces; wait 10 min + restart (TWO) | CE | CE | ✓ |
| 3 | Order: NCC + attach → PE rule → approve → ESTABLISHED, restart, test | BCAD | BCAD | ✓ |
| 4 | Serverless 403 on subnet-ID allow-list → NSP Transition + `AzureDatabricksServerless` tag | D | D | ✓ |
| 5 | Model serving build fails under Restricted → `outbound_network`, ML Build, allow PyPI | A | A | ✓ |
| 6 | Default: service endpoints + NAT IPs; PENDING 14 days → EXPIRED (TWO) | DE | AD | ✗ |
| 7 | Re-test (3.2 Q3 / 3.3 Q7): pypi denied by firewall → firewall application rule, not NSG | C | C | ✓ |

### Weak spots

- **Firewall vs NSG: fixed** on this re-test, after two misses. Re-test once more in a later section.
- **Serverless egress control (Q1, also 3.2 Q6 D): still open.** Picked "NCC private endpoint rule that targets the hub firewall". An NCC private endpoint rule connects serverless *to one of your resources* (storage, Key Vault, SQL, a Private Link service). It doesn't route serverless's general egress through your firewall. Serverless egress is restricted with a **network policy** (Full / Restricted + allow-list, dry-run, evidence in `system.access.outbound_network`). Rule of thumb: **NCC = how serverless reaches your things. Network policy = what serverless may reach at all.** Re-test next quiz.
- **One network policy per workspace (Q6 E).** Each workspace links to **exactly one** policy. Workspaces without an assignment get the account's default policy (editable, not deletable). Also missed A: the default serverless connectivity with no private endpoint is **service endpoints for storage, NAT IPs for everything else**. Re-test.
- IP access lists vs Private Link (from 3.3): still open, re-test.

## 3.5 Customer-Managed Keys (2026-11-30)

Score: **6/7** (5/6 on 3.5, plus one 3.4 re-test). Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | `KeyVaultAccessForbidden` at cluster launch → disk encryption set identity | C | C | ✓ |
| 2 | MS/disk CMK can't be disabled; serverless workspace needs only MS key (TWO) | BE | BE | ✓ |
| 3 | Order: new key version → update workspace → keep old 24 h → disable old | CADB | CADB | ✓ |
| 4 | Emergency switch for notebooks, secrets, query history → managed services CMK | A | A | ✓ |
| 5 | Double encryption on an existing workspace → creation-only, new workspace + migrate | D | D | ✓ |
| 6 | Specific vs versionless key; query history columns encrypted (TWO) | AD | AC | ✗ |
| 7 | Re-test (3.4 Q1): SaaS allow-list + private SQL → Restricted network policy + NCC PE rule | B | B | ✓ |

### Weak spots

- **NCC vs network policy: fixed** on this re-test. Re-test once more in a later section.
- **Managed disk CMK and FedRAMP (Q6 D).** Managed disk CMK is **unsupported** on FedRAMP workspaces. The other true statement was C: with managed services CMK, the query history system table encrypts `statement_text` and `error_message` by default. Minor detail. Re-test once.
- Still open: one network policy per workspace / default serverless connectivity (3.4 Q6), and IP access lists vs Private Link (3.3 Q6).

## 3.6 Perimeter and Compliance (2026-11-30)

Score: **4/7** (4/6 on 3.6, missed the 3.4 re-test). Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | IP allow list breaks SCC cluster launch → add NAT egress IP or back-end PL | A | A | ✓ |
| 2 | PL traffic not filtered by IP lists; public outside HQ rejected (TWO) | CD | CD | ✓ |
| 3 | Order: account defaults → deploy workspace → cluster policies → regulated data | DCBA | CBDA | ✗ |
| 4 | CSP permanent after regulated data → separate workspace for DC-series | B | B | ✓ |
| 5 | ACU alone still starts the add-on charge | D | D | ✓ |
| 6 | ACU window / not serverless; 14-day audit deletion (TWO) | BD | BE | ✗ |
| 7 | Re-test (3.4 Q6): default policy applies; exactly one policy per workspace | D | C | ✗ |

### Weak spots

- **IP access lists vs Private Link: fixed** (Q2, after the 3.3 miss).
- **One network policy per workspace / default policy: missed twice** (3.4 Q6 E, 3.6 Q7). The rules: every account has a **default policy**, which applies to any workspace without an explicit assignment. It can be **edited but not deleted**. **Each workspace links to exactly one policy**, so there's no stacking and no "most restrictive wins". To make new workspaces Restricted by default, **edit the default policy** to Restricted. Re-test next quiz.
- **No Azure Policy built-in for CMK (Q6 D).** Already covered in S2 2.6 and repeated in 3.6 D: none of the nine built-ins checks CMK. Audit the workspace `encryption` properties with **Resource Graph**, or write a custom policy. Re-test.
- **Ordering, cluster policies (Q3).** Put "update cluster policies" first. Cluster policies live **inside a workspace**, so they can't come before the workspace is deployed. Logic: account defaults (shape new workspaces) → deploy → adjust policies inside it → only then regulated data. Minor.
