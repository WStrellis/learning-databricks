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
