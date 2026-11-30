# S2 quiz log

## 2.1 Microsoft Entra ID Native Integration (2026-11-28)

Score: **6/7** (6/6 on 2.1, plus one Section 1 re-test). Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | Blocked at sign-in, nothing in `system.access.audit` → Entra sign-in logs | D | D | ✓ |
| 2 | CA on the AzureDatabricks app covers browser + Azure CLI; Databricks OAuth secret bypasses Entra (TWO) | CD | CD | ✓ |
| 3 | Order: P1 + CA Administrator → new policy → target AzureDatabricks app → grant control and enable | BACD | BACD | ✓ |
| 4 | Partner from another tenant → B2B guest in the home tenant, AIM uses email | B | B | ✓ |
| 5 | Sign in again every 4 hours → CA sign-in frequency | A | A | ✓ |
| 6 | Managed services CMK → AzureDatabricks app gets Key Vault Crypto Service Encryption User | C | C | ✓ |
| 7 | Re-test (S1 1.1): what an Owner can do with the managed RG (TWO) | AB | BD | ✗ |

### Weak spots

- **Managed RG deny assignment: missed again** (S1 mixed quiz Q1, now 2.1 Q7). Both times picked "add an NSG rule". The **system deny assignment blocks writes to every resource in the managed RG, Owner included**, so NSG rules, disk resizes and VM changes are all out. What's left: **read** (browse, view the deny assignment under IAM), **delete the whole workspace** (takes the RG with it), and **choose the RG name at creation**. If you need your own NSG rules, that's **VNet injection**, where the VNet and NSG live in your own RG. Re-test in the next quiz.
- 2.1 content: none this round.

## 2.2 Automatic Identity Management (2026-11-28)

Score: **7/7** (6/6 on 2.2, plus one Section 1 re-test). Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | Service principal appears on first use, not when its group is added | A | A | ✓ |
| 2 | AIM: any Entra edition, no admin role; nested groups and SPs (TWO) | BD | BD | ✓ |
| 3 | Order: readiness report → enable AIM → validate in audit log → disable SCIM | CADB | CADB | ✓ |
| 4 | Entra deletion deactivates but doesn't revoke tokens → Token report | C | C | ✓ |
| 5 | Synced groups, including child groups, need workspace assignment | D | D | ✓ |
| 6 | AIM off: users and SPs stay, AIM groups lose members → set up SCIM first | B | B | ✓ |
| 7 | Re-test (S1 1.1): deny assignment blocks Owner's NSG change; VNet injection to own the NSG (TWO) | AC | AC | ✓ |

### Weak spots

- **Managed RG deny assignment: fixed** on this re-test (missed in the S1 mixed quiz and the 2.1 quiz). Re-test once more in a later section to confirm it has stuck.
- 2.2 content: none this round.

## 2.3 Service Principals, Managed Identities, and API Auth (2026-11-28)

Score: **7/7**. Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | Power BI M2M fails after about an hour with an Entra SP → Databricks-managed SP | C | C | ✓ |
| 2 | ADF with no secrets: register MI as Entra SP by client ID; token for the AzureDatabricks resource (TWO) | AD | AD | ✓ |
| 3 | Contributor not in workspace → two management-token headers on first call | B | B | ✓ |
| 4 | Order: create SP → federation policy → workflow env vars → run | DBAC | DBAC | ✓ |
| 5 | 90-day PAT cap: `maxTokenLifetimeDays` per workspace, new tokens only, revoke old via Token report | A | A | ✓ |
| 6 | PATs: 90-day idle revocation; toggle off/on restores unexpired tokens (TWO) | BC | BC | ✓ |
| 7 | `ARM_USE_MSI=true` + `ARM_CLIENT_ID` → `azure-msi` | D | D | ✓ |

### Weak spots

- None this round. Westley said the current difficulty is fine (2026-11-28), so keep this style.

## 2.4 Storage and Key Vault Integration (2026-11-28)

Score: **7/7**. Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | Connector recreated often → user-assigned identity (survives, pre-grantable) | B | B | ✓ |
| 2 | Only your connector through the firewall: resource instance rule, then drop trusted services (TWO) | AC | AC | ✓ |
| 3 | Serverless 403 after subnet allowlisting → NSP Transition + `AzureDatabricksServerless` tag, or NCC PE | D | D | ✓ |
| 4 | Order: access-policy vault → create scope as KV Contributor user → grant READ → `dbutils.secrets.get` | BDCA | BDCA | ✓ |
| 5 | UNAUTHENTICATED on scope creation → caller needs KV Contributor/Contributor/Owner on the vault | A | A | ✓ |
| 6 | Scope reads every secret in its vault; one vault per scope, no RBAC vaults (TWO) | BD | BD | ✓ |
| 7 | Non-storage Azure API with no secret, also from a warehouse → UC service credential + Python UDF | C | C | ✓ |

### Weak spots

- None this round.

## 2.5 Integrating Azure Services (2026-11-28)

Score: **7/7**. Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | ADF with no PATs or secrets → user-assigned MI (Contributor or Entra-managed SP) | D | D | ✓ |
| 2 | ADF Job activity: serverless via Serverless option; SHIR 5.52.0.0+ for job parameters (TWO) | BC | BC | ✓ |
| 3 | "Unable to parse credentials from Azure Active Directory account" → cross-tenant DevOps, use a DevOps PAT | A | A | ✓ |
| 4 | Per-viewer UC row filters in Power BI → Entra SSO + DirectQuery | C | C | ✓ |
| 5 | Order: inventory → rebuild in Lakeflow → side by side → switch and decommission | DCAB | DCAB | ✓ |
| 6 | Purview lineage: `system.access` + SELECT on lineage tables; running SQL warehouse (TWO) | AD | AD | ✓ |
| 7 | Genie Agents missing on a CSP workspace → partner-powered AI features off by default under CSP | B | B | ✓ |

### Weak spots

- None this round.

## 2.6 Monitoring, Policy, and Cost Integrations (2026-11-28)

Score: **6/7**. Placeholder-only format instructions.

| # | Topic | Answer | Correct | Result |
|---|---|---|---|---|
| 1 | UC grant events missing from Log Analytics → account-level, use `system.access.audit` | B | B | ✓ |
| 2 | Deny non-injected workspaces and public IPs → *in a virtual network* + *Clusters disable public IP* (TWO) | CD | CD | ✓ |
| 3 | CMK via Azure Policy → no built-in, custom policy | A | A | ✓ |
| 4 | Order: LA + Sentinel → diagnostic setting → verify rows → analytics rule | BCDA | BCDA | ✓ |
| 5 | Invoiced cost by team → Cost Management; DBUs at list price → billing tables | D | D | ✓ |
| 6 | Sentinel: no Databricks connector; federation needs a publicly reachable workspace (TWO) | AD | AB | ✗ |
| 7 | Policy remediation blocked in managed RG → tag the workspace + Databricks compute tags | C | C | ✓ |

### Weak spots

- **Sentinel data lake federation limits (Q6).** Picked "federation can write back to UC tables" (D) instead of "needs a publicly reachable workspace, no private endpoints" (B). Federation to UC is **read-only**. The other limits: **publicly reachable workspace (no private endpoints)**, **classic (hybrid) workspaces only**, **max 100 connector instances per tenant**, and an **Entra SP with Data Reader + External Use Schema**, external data access on the metastore, secret in Key Vault. Re-test in the next quiz. **Fixed** in the 3.1 quiz (2026-11-29, see S3-quiz-log.md).
- **Managed RG deny assignment: confirmed** (Q7, a third correct answer after the earlier misses).
