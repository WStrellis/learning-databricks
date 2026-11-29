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
