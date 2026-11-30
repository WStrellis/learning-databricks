# S2: Azure Databricks Cloud Integrations

Course: [Azure Databricks Platform Architect](https://customer-academy.databricks.com/learn/courses/7541/azure-databricks-platform-architect) (Databricks Academy)

Overlap with S1: tenant binding, the first account admin, and the account console Security page are in [S1 1.4 Account Administration on Azure](S1-workspace-administration.md#14-account-administration-on-azure). The Entra application ID first came up in [S1 1.1](S1-workspace-administration.md#11-azure-databricks-service-architecture). The notes below cover what this section adds.

<!-- index:start -->
**Contents**

- [2.1 Microsoft Entra ID Native Integration](#21-microsoft-entra-id-native-integration)
  - [A. No SSO to configure](#a-no-sso-to-configure-%EF%B8%8F)
  - [B. Conditional Access and MFA inherit from the tenant](#b-conditional-access-and-mfa-inherit-from-the-tenant-%EF%B8%8F)
  - [C. Guests and cross-tenant scenarios](#c-guests-and-cross-tenant-scenarios-%EF%B8%8F)
  - [D. What stays configurable on the Databricks side](#d-what-stays-configurable-on-the-databricks-side)
  - [Quick review](#-quick-review)
- [2.2 Automatic Identity Management](#22-automatic-identity-management)
  - [A. AIM is the default](#a-aim-is-the-default-%EF%B8%8F)
  - [B. Provisioning behavior and sync cadence](#b-provisioning-behavior-and-sync-cadence-%EF%B8%8F)
  - [C. SCIM: still supported, no longer the default](#c-scim-still-supported-no-longer-the-default)
  - [D. Migrating and coexisting](#d-migrating-and-coexisting-%EF%B8%8F)
  - [Quick review](#-quick-review-1)
- [2.3 Service Principals, Managed Identities, and API Auth](#23-service-principals-managed-identities-and-api-auth)
  - [A. Service principal types](#a-service-principal-types-%EF%B8%8F)
  - [B. Managed identities: no secrets at all](#b-managed-identities-no-secrets-at-all-%EF%B8%8F)
  - [C. Databricks OAuth, token federation, and unified auth](#c-databricks-oauth-token-federation-and-unified-auth-%EF%B8%8F)
  - [D. Personal access tokens, discouraged](#d-personal-access-tokens-discouraged-%EF%B8%8F)
  - [Quick review](#-quick-review-2)
- [2.4 Storage and Key Vault Integration](#24-storage-and-key-vault-integration)
  - [A. Access connector patterns](#a-access-connector-patterns-%EF%B8%8F)
  - [B. Through the storage firewall](#b-through-the-storage-firewall-%EF%B8%8F)
  - [C. Key Vault-backed secret scopes](#c-key-vault-backed-secret-scopes-%EF%B8%8F)
  - [D. Passthrough is gone, service credentials are here](#d-passthrough-is-gone-service-credentials-are-here-%EF%B8%8F)
  - [Quick review](#-quick-review-3)
- [2.5 Integrating Azure Services](#25-integrating-azure-services)
  - [A. Azure Data Factory](#a-azure-data-factory-%EF%B8%8F)
  - [B. Azure DevOps: Git folders and pipelines](#b-azure-devops-git-folders-and-pipelines-%EF%B8%8F)
  - [C. Power BI](#c-power-bi-%EF%B8%8F)
  - [D. Purview, Azure OpenAI, and the rest](#d-purview-azure-openai-and-the-rest)
  - [Quick review](#-quick-review-4)
- [2.6 Monitoring, Policy, and Cost Integrations](#26-monitoring-policy-and-cost-integrations)
  - [A. Diagnostic settings and the audit system table](#a-diagnostic-settings-and-the-audit-system-table-%EF%B8%8F)
  - [B. Sentinel and SIEM patterns](#b-sentinel-and-siem-patterns)
  - [C. Azure Policy built-ins for Azure Databricks](#c-azure-policy-built-ins-for-azure-databricks-%EF%B8%8F)
  - [D. Defender, the security baseline, and cost visibility](#d-defender-the-security-baseline-and-cost-visibility)
  - [Quick review](#-quick-review-5)

Sections: [S1 Workspace administration](S1-workspace-administration.md) · **S2 Cloud integrations** · [S3 Networking and security](S3-networking-security.md) · [Vocabulary](../vocabulary.md)
<!-- index:end -->

---

## 2.1 Microsoft Entra ID Native Integration

Lecture, 10 min. Theme: *identity you don't have to wire.*

Objectives: explain why Azure Databricks needs no SSO configuration; apply Conditional Access and tenant MFA implications.

### A. No SSO to configure ⚠️

- On **AWS and Google Cloud**, an admin sets up SSO in the account console. On **Azure there's nothing to configure.**
- **Entra ID login is on by default** for the account console and every workspace, over **OpenID Connect**. The account is bound to your tenant.
- The account console still has a **Security → Identity provider setup** tab. On Azure, the work there is **identity management and federation policies**, not choosing a sign-in method.

**A browser login to a workspace** (lesson diagram):

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant W as Workspace<br/>adb-{id}.{n}.azuredatabricks.net
    participant E as Microsoft Entra ID<br/>(tenant)
    participant CA as Conditional Access<br/>(policies for AzureDatabricks app)
    U->>W: 1. Open workspace URL
    W->>E: 2. OpenID Connect redirect (audience 2ff814a6-...)
    E->>CA: 3. Evaluate policies for app AzureDatabricks
    CA-->>E: 4. Require MFA / compliant device / allow
    E-->>U: 5. Sign-in and MFA challenge
    U->>W: 6. ID token (tid, oid, upn)
    W-->>U: 7. Session, plus JIT provisioning on first login
```

**The details that matter:**

| Item | Fact |
|---|---|
| **The application** | Enterprise app **`AzureDatabricks`** in every tenant, fixed app ID **`2ff814a6-3304-4ab8-85cb-cd0e6f879c1d`** |
| What that app ID is used for | **Audience of Entra ID access tokens** issued for Azure Databricks, **target of Conditional Access policies**, and the principal you grant **Key Vault Crypto Service Encryption User** (or an access policy with get, wrapKey, unwrapKey) for **customer-managed keys** |
| **Tenant binding** | Account tied to the tenant ID. Moving a workspace to another tenant is **unsupported**: it stays in the original account. Several tenants → the account console opens your **default** tenant's account; reach another tenant's account from a workspace in that tenant. |
| **Users** | A workspace admin can add **any user in the workspace's Entra tenant, B2B guests included**. Automatic identity management uses the **guest's email as the username**. **Identity federation is on for every new workspace and can't be turned off.** |
| **Token claims checked** | **`aud`** = the app ID, **`iss`** = `https://sts.windows.net/{tenant-id}/`, **`tid`** = the workspace's tenant |

> Exam angles:
> - "Configure SSO for Azure Databricks" → nothing to configure. Entra ID over OIDC is native.
> - "Which object do you target with Conditional Access / grant Key Vault access for CMK?" → the **AzureDatabricks** enterprise app, ID `2ff814a6-...`.
> - "Entra ID token rejected" → check `aud`, `iss`, `tid` against the app ID and the workspace's tenant. (Databricks OAuth tokens and federated tokens use other audiences; see Course vs docs.)

### B. Conditional Access and MFA inherit from the tenant ⚠️

| Where policy lives | What you can require | Side effects to expect |
|---|---|---|
| **Entra admin center → Entra ID → Conditional Access → New policy**. Target resource: search the app ID or the name **AzureDatabricks**. | **MFA**, **compliant or hybrid-joined devices**, **named locations**, **sign-in risk** levels | A CA policy on **Azure DevOps** plus one on Azure Databricks can **break Git folder clones** with a denied-access error. Fix: exclude Azure Databricks IPs or the affected users. |
| Needs **Entra ID P1**. Risk-based policies need **ID Protection (a P2 feature)**. Role to create them: **Conditional Access Administrator**. | **Session controls** such as **sign-in frequency** | **Service principals** are governed by **Conditional Access for workload identities**, a separately licensed feature (**Microsoft Entra Workload ID Premium**). |
| The Azure security baseline lists CA for the data plane as **supported and enabled by default**. | Policies run **whenever Entra issues the token**: browser logins **and** Entra token flows like the **Azure CLI**. A **Databricks OAuth secret never passes through Entra**, so **no CA policy touches it**. | **Blocked sign-ins never reach Databricks.** The evidence is in the **Entra sign-in logs**, not the Databricks audit table. |

> Exam angles:
> - "User blocked at login, nothing in `system.access.audit`. Where do you look?" → **Entra sign-in logs**.
> - "Require MFA for a service principal" → **not possible**: service principals can't do MFA. CA for **workload identities** (Workload ID Premium) can only **block** access, based on location or risk. And a **Databricks OAuth secret** (M2M) bypasses Entra entirely, so CA never sees it.
> - "Git folder clone suddenly fails with access denied" → CA on Azure DevOps interacting with Databricks. Exclude Databricks IPs or the users.
> - "Licensing for risk-based CA" → P2 (ID Protection). Basic CA → P1.

### C. Guests and cross-tenant scenarios ⚠️

| Scenario | What works |
|---|---|
| Partner user from another tenant | Invite them as a **B2B guest in the workspace's home tenant**, then add them. AIM uses the guest's **email** as the username. |
| Users spread across several tenants | AIM reads the **home tenant only**, including matching B2B guest objects there. It **doesn't read another tenant's directory**. Check guest identity matching and the **migration readiness report**. |
| Publishing to Power BI as a guest | **Not supported.** Users publish only to Power BI workspaces in their **home** tenant. |
| Workspace moved to a new tenant | **Unsupported.** The workspace stays in the original account. Plan a **new workspace and migrate**. |

### D. What stays configurable on the Databricks side

| Provisioning | Authentication controls | Perimeter |
|---|---|---|
| **Automatic identity management (AIM)** toggle and its **account access denylist (up to 100 rules)**, both under **Security → Identity provider setup → Identity management** | **Federation policies** for OAuth token federation: **account-wide** under Identity provider setup, **per service principal** under its **Credentials & secrets** tab | **IP access lists** for the account console and for workspaces, **1,000 entries each** |
| **Just-in-time (JIT) provisioning**: on by default for accounts created after **May 1, 2025**, and **always on when AIM is enabled** | **Token report** under Security: filter, export, and **revoke personal access tokens account-wide** | **Context-based ingress control** is the recommended primary control (**GA for workspace policies**, **Beta for the account-console policy**) |
| **SCIM** where you still need it (lesson 2.2) | Workspace toggles for **PATs and their maximum lifetime** (lesson 2.3) | **Private Link** and public network access (Section 3) |
| | | **No Databricks-side session timeout is documented.** Sign-in frequency is an **Entra Conditional Access session control**. |

**Don't carry AWS vocabulary over.** *Unified login* and *emergency access* are documented for AWS and Google Cloud accounts only. The Azure docs cover neither, even though the generic description of the Identity provider setup tab lists a Unified login section. The Azure version of "emergency access" is a **break-glass Entra account excluded from Conditional Access** that holds **Contributor or Owner on the workspace resource**: that user gets **workspace admin** when they click **Launch Workspace** in the Azure portal (same rule as [S1 1.4](S1-workspace-administration.md#14-account-administration-on-azure)).

> Exam angles:
> - "Make users sign in again every 4 hours" → **Entra CA sign-in frequency**, not a Databricks setting. Note: sign-in frequency is a **periodic reauthentication interval**, not an inactivity timeout. It's enforced when the app next goes to Entra for a token, so it doesn't guarantee an idle session ends at the mark.
> - "Revoke every PAT a departed user created, across workspaces" → **account console Token report**.
> - "Stop AIM from bringing in certain users" → the AIM **account access denylist** (max 100 rules).
> - "Emergency access if CA locks everyone out" → break-glass Entra account excluded from CA, with Contributor/Owner on the workspace.

### Key takeaways

- Entra ID login is native: OIDC against the **AzureDatabricks** app (`2ff814a6-3304-4ab8-85cb-cd0e6f879c1d`). No identity provider to configure in the account console.
- Conditional Access and MFA are **tenant policies** (Entra ID P1) targeting that app. Blocked sign-ins show only in **Entra** logs.
- AIM supports matching B2B guest objects in the **home tenant**. It can't read another tenant's directory.
- Workspaces can't move between tenants.
- Databricks-side controls: AIM and JIT, federation policies, token report, IP access lists, context-based ingress. **Periodic reauthentication (sign-in frequency) belongs to Entra.**

### Course vs docs

- **Two dates, two features. Don't mix them up.** This lesson: **JIT provisioning** is on by default for accounts created after **May 1, 2025**. [S1 1.4](S1-workspace-administration.md#14-account-administration-on-azure): **AIM** is on for accounts created after **August 1, 2025**. Not a conflict, but an easy swap on a quiz.
- "No Databricks-side session timeout is documented" is the course's wording for Azure. The Entra answer is sign-in frequency, which forces **periodic reauthentication**. It isn't an idle timeout ([session lifetime docs](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-session-lifetime)). Recheck the Databricks side before relying on it, since workspace settings change often.
- **Token audience.** The lesson says the app ID is the audience of *every* token. That's true for **Entra ID access tokens**, but [OAuth federation policies](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy) accept the audiences you configure (default: the Databricks account ID), and Databricks-issued OAuth tokens don't come from Entra at all.
- **Service principals and MFA.** Service principals can't do MFA. [CA for workload identities](https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity) supports only the **Block** grant control.
- Things likely to change: context-based ingress for the account console (Beta), and the AIM denylist limit (100 rules).
- No conflicts found with S1 or DP-750 notes.

### Official references (from the lesson, checked 2026-10-27)

- [Authentication and access control](https://learn.microsoft.com/en-us/azure/databricks/security/auth/)
- [Manage users](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users)
- [Get Entra ID tokens manually](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/aad-token-manual)
- [API access permissions](https://learn.microsoft.com/en-us/azure/databricks/security/auth/api-access-permissions)
- [Workload identities FAQ](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-faqs)
- [Automatic identity management](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/)
- [Migrate to AIM](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim)
- [SCIM provisioning with Entra ID](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad)

### ⚡ Quick review

- [ ] Why is there no SSO to configure on Azure? What protocol does the login use?
- [ ] What's the AzureDatabricks app ID, and what 3 things is it used for?
- [ ] Which 3 token claims does a workspace check, and what must each equal?
- [ ] What Entra license does Conditional Access need? Risk-based policies?
- [ ] How do you put Conditional Access on a service principal? Does CA apply to a Databricks OAuth secret?
- [ ] A user is blocked at sign-in. Where's the evidence?
- [ ] Why might Git folder clones break, and how do you fix it?
- [ ] How do you bring in a partner from another tenant? Can AIM read their home tenant?
- [ ] Can a B2B guest publish to Power BI in your tenant?
- [ ] Where do you force periodic reauthentication? Is that the same as an idle timeout?
- [ ] JIT default date vs AIM default date
- [ ] What's the Azure equivalent of AWS "emergency access"?

---

## 2.2 Automatic Identity Management

Lecture, 12 min. Theme: *identities that arrive on their own.*

Objectives: operate AIM as the default provisioning path; migrate from SCIM and manage coexistence.

### A. AIM is the default ⚠️

- **Automatic identity management (AIM)** lets Azure Databricks read **users, groups, nested groups, and service principals** straight from your Entra tenant. **No enterprise application, no SCIM token, no Entra admin role.**
- **GA on September 10, 2025.** **On by default for accounts created after August 1, 2025** (matches [S1 1.4](S1-workspace-administration.md#14-account-administration-on-azure)).
- Older accounts turn it on in the **account console → Security → Identity provider setup → Identity management**. The change takes **5 to 10 minutes**.
- Needs: **Premium tier**, a **single Entra tenant**, and **at least one identity-federated workspace**.

**How identities arrive** (lesson diagram):

```mermaid
flowchart LR
    entra["Microsoft Entra ID<br/>users, groups, nested groups, service principals"]
    jit["First login, JIT"]
    adm["Admin adds an Entra group<br/>in the account or workspace UI"]
    dash["Dashboard shared with an Entra user<br/>joins the account at next login"]
    acct["Databricks account<br/>identities created on first use or when an admin adds them"]
    ws["Workspace<br/>assignment is a separate step"]
    entra -. "lookup and sync" .-> acct
    jit --> acct
    adm --> acct
    dash --> acct
    acct --> ws
```

**AIM vs SCIM:**

| Capability | Automatic identity management | SCIM provisioning |
|---|---|---|
| Users | Yes: on first login, when an admin adds them, or when a dashboard is shared with them | Yes, pushed by the Entra app |
| **Groups** | Yes, **including nested groups** (transitive membership) | **Direct members only, no nesting** |
| **Service principals** | Yes, **on first use** | **Not supported** by the Entra gallery app |
| **Entra prerequisites** | **None**: any Entra edition, no admin role | **Cloud Application Administrator**; **Entra Premium** to provision groups |
| Workspaces | Requires **identity federation** (on for every new workspace) | Account-level or legacy workspace-level connectors |
| Directory scope | **Home tenant**, including matching B2B guest objects | B2B provisioning depends on the connector; inspect identity matching |

> Exam angles:
> - "Need nested Entra groups / service principals in Databricks without granting an Entra admin role" → **AIM**.
> - "Customer on Entra Free, wants groups provisioned" → AIM (SCIM groups need Entra Premium).

### B. Provisioning behavior and sync cadence ⚠️

| Just-in-time | Group membership refresh | Things that surprise people |
|---|---|---|
| **JIT is always on when AIM is on, and can't be disabled** | **Browser login**: memberships sync if **more than 5 minutes** have passed since the last sync | Synced groups are **account-level**. **Assigning them to a workspace is a manual step**, and a **child group must be assigned itself** before it can hold workspace-object permissions. |
| Users are created at first login, when an admin adds them, or when a dashboard is shared with them. They join the **account** at login, **not the workspace**. | **Tokens and jobs**: under 10 min since last sync → no refresh. **10 to 40 min** → asynchronous refresh. **Over 40 min** → refresh **before the request completes**. | **A group rename isn't pushed**: it syncs when an account admin **opens the group's detail page** |
| **Service principals** are created on **first use** (token auth or job run), **not when their group is added** | **SCIM** syncs on its own cycle, **every 20 to 40 minutes** | **An email change creates a new user** instead of updating the old one |
| | | **Users deleted in Entra are deactivated on the next sync. Their tokens are not revoked.** |

**Identity attributes (Beta).** AIM can sync a fixed set of **nine Entra user attributes** onto account users: `title`, `userType`, `locality`, `region`, `country`, `costCenter`, `organization`, `division`, `department`.
- Purpose: **Unity Catalog ABAC** policies can use them, for example to mask a column unless the user's `country` matches the data.
- An account admin turns on the **Identity Attribute Control List** preview (account console → Previews). The control list is an **account-level allowlist** of which of the nine attributes may be written. Every AIM sync reconciles stored values against it.
- **Users only**, one value each, **read-only** in the console (User management → user → Identity attributes tab).
- Entra has **no native source for `costCenter` or `division`**, so those need a **custom extension attribute**.
- Refresh: the signed-in user within about **5 minutes**, everyone else within **5 days**.

**Evidence in the audit log.** Identities created by AIM carry `request_params.endpoint = 'autoUserCreation'`, and group memberships carry `groupMembershipType = 'IdentityProvider'`, in `system.access.audit`. AIM-managed identities show as **External** in the UI and **can't be edited there**.

> Exam angles:
> - "Service principal's group was added but the SP isn't in Databricks" → SPs appear on **first use**, not when their group is added.
> - "Entra group synced, but it can't be granted on a workspace object" → **assign the group to the workspace** (and assign child groups on their own).
> - "User left, removed from Entra, but their PAT still works" → deactivation doesn't revoke tokens. **Revoke in the Token report** (2.1 D).
> - "User's email changed and they lost access" → AIM made a **new user**.
> - "Prove a user came from AIM" → `system.access.audit`, `request_params.endpoint = 'autoUserCreation'`.

### C. SCIM: still supported, no longer the default

SCIM uses the Entra gallery app **Azure Databricks SCIM Provisioning Connector** with a SCIM URL and token from the account console. Databricks recommends AIM, but SCIM still works.

| Where SCIM still wins | Where SCIM loses |
|---|---|
| Existing **B2B provisioning flows** that haven't passed AIM readiness checks | The gallery connector **doesn't provision nested groups or service principals**. Check its documented attribute mappings for updates. |
| Estates that depend on **`externalId` matching** or **locally modified group memberships** | Needs **Cloud Application Administrator** and **Entra Premium** for groups |
| Organizations that require an **Entra-side provisioning record** for every identity | **20 to 40 minute cycles**. The connector **isn't available in Azure China**. |

### D. Migrating and coexisting ⚠️

**Migration steps, in order:**
1. Run the **AIM readiness report**: external ID and group membership mismatches, and which workspaces are identity-federated.
2. Audit automations that reference service principals **by display name**. AIM overwrites display names from Entra, so reference the **application ID** instead.
3. Optionally configure the **account access denylist** to block specific users, groups, or SPs from being provisioned (contractors, test accounts). Then notify workspace admins.
4. **Enable AIM** under Security → Identity provider setup → Identity management. Wait 5 to 10 minutes.
5. **Validate** as an account admin (add a user and a group from Entra) and as a workspace admin (add a user, share an asset with a group).
6. Confirm in `system.access.audit` using the **`autoUserCreation`** endpoint.
7. **Disable SCIM only if** all three hold: **no nested groups are relied on**, **`externalId` values already match Entra object IDs**, and **no memberships were modified locally**. Otherwise **keep both running**.

**Coexistence rules:**
- **SCIM keeps managing the identities it created**, and AIM ignores those.
- **AIM never removes memberships that SCIM synced.**
- Use the readiness report to fix identity and membership mismatches **before** changing provisioning paths.
- **Turning AIM off later**: users and SPs stay, but **the groups AIM manages lose all their members**. So **set up SCIM first** so it can take over membership sync if you ever need to reverse.

> Exam angles:
> - "First step of a SCIM → AIM migration" → **run the readiness report**.
> - "Jobs broke after enabling AIM because a script looks up the SP by name" → AIM overwrote display names. Use the **application ID**.
> - "Can we switch off SCIM now?" → only if no nested groups are relied on, `externalId` matches Entra object IDs, and no local membership edits. Otherwise run both.
> - "Need to roll back AIM without breaking group permissions" → **stand up SCIM first**, then turn AIM off.

### Key takeaways

- AIM is GA (September 10, 2025) and the default for accounts created after August 1, 2025. Older accounts flip the switch under Security → Identity provider setup.
- It syncs users, groups, nested groups, and service principals with no Entra app and no admin role. JIT is always on. Identity attributes (Beta) add nine user attributes for UC ABAC.
- Browser logins refresh memberships after 5 minutes, tokens and jobs within 40 minutes. Groups still need workspace assignment.
- Keep existing SCIM until the migration conditions are met. The gallery connector doesn't provision nested groups or service principals.
- Migrate with the readiness report, validate through the audit table, and keep SCIM in parallel unless the three disable conditions hold.

### Course vs docs

- Consistent with 2.1: JIT is on by default for accounts created after May 1, 2025 (2.1), and **always on when AIM is enabled** (here). AIM's own default date is August 1, 2025.
- Things likely to change: identity attributes and the Identity Attribute Control List are **Beta/preview**, and UC ABAC column masking with them is documented as Beta. The 9-attribute list may grow.
- No conflicts found with S1 or 2.1.

### Official references (from the lesson, checked 2026-10-27)

- [Automatic identity management](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/)
- [Migrate to AIM](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/migrate-to-aim)
- [SCIM provisioning with Entra ID](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/scim/aad)
- [Identity attributes](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/identity-attributes/)
- [Account access denylist](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/account-access-denylist)

### ⚡ Quick review

- [ ] When did AIM go GA, and which accounts have it on by default? What does it need?
- [ ] Name 3 things AIM handles that the SCIM gallery connector doesn't.
- [ ] When is a service principal created under AIM?
- [ ] Group membership refresh: browser login vs tokens and jobs (the 5 / 10 / 40 minute rules)
- [ ] What happens on an Entra group rename? An email change? A user deleted in Entra?
- [ ] Why can't a synced child group hold workspace-object permissions yet?
- [ ] Which 9 attributes can identity attributes sync, and which 2 need a custom extension attribute?
- [ ] How do you prove an identity came from AIM?
- [ ] First migration step? Why reference SPs by application ID?
- [ ] The 3 conditions for turning SCIM off
- [ ] What breaks if you turn AIM off, and how do you prepare?

---

## 2.3 Service Principals, Managed Identities, and API Auth

Lecture, 12 min. Theme: *the right identity for every caller.*

Objectives: choose between Databricks-managed and Entra ID service principals; authenticate from Azure services with managed identities.

### A. Service principal types ⚠️

| | **Databricks-managed** (default choice) | **Microsoft Entra ID-managed** (Azure-native) |
|---|---|---|
| What it is | Created in the **account console or workspace settings**. Exists **only in Databricks**. | An **Entra application or a managed identity**, registered in Databricks by its **application (client) ID** |
| How it authenticates | **Databricks OAuth M2M**: up to **5 OAuth secrets**, each valid **up to 2 years**. Access tokens valid **1 hour**. | An **Entra token for the AzureDatabricks resource**, **or** a **Databricks OAuth secret created in Databricks** (not the Entra client secret) |
| Use it for | Anything that talks **only to Databricks**: CI/CD, jobs, BI service accounts | Only when the same principal must **also reach other Azure resources**, or when the caller is an **Azure service with a managed identity** |

**The one-hour trap.** Entra access tokens expire after **60 to 90 minutes**, and Databricks recommends **against minting them by hand**. An **Entra-managed SP used from Power BI in M2M mode can't refresh its token**, so any refresh longer than an hour fails. A **Databricks-managed SP refreshes automatically**.

> Exam angles:
> - "CI/CD pipeline that only calls Databricks APIs" → **Databricks-managed SP** with OAuth M2M.
> - "Same identity must read Key Vault / ADLS and call Databricks" → **Entra-managed SP** (or a managed identity).
> - "Power BI refresh fails after about an hour with an Entra SP" → switch to a **Databricks-managed SP**.

### B. Managed identities: no secrets at all ⚠️

**An Azure service authenticating with its managed identity** (lesson diagram):

```mermaid
sequenceDiagram
    participant ADF as Data Factory<br/>user-assigned managed identity
    participant E as Entra ID token service
    participant W as Workspace
    ADF->>E: 1. Request token for resource 2ff814a6-3304-4ab8-85cb-cd0e6f879c1d
    E-->>ADF: 2. Entra access token, aud = AzureDatabricks
    ADF->>W: 3. POST /api/2.2/jobs/run-now with Bearer token
    Note over W: 4. Identity is an Entra-managed service principal in the workspace
    W-->>ADF: 5. run_id
```

**Details:**
- **Register the identity:** add the managed identity to the account or workspace as an **Entra ID-managed service principal**, using its **client ID**. Databricks recommends **user-assigned** managed identities.
- **Databricks CLI and Terraform:** set **`ARM_USE_MSI=true`** and **`ARM_CLIENT_ID`** with **`DATABRICKS_HOST`**, and assign the identity to the workspace (recommended). The alternative, **`DATABRICKS_AZURE_RESOURCE_ID`**, needs **Contributor or Owner on the workspace resource**.
- **Tool support (per the lesson):** the **Go SDK, the CLI, and Terraform** support managed identity auth. The **Python and Java SDKs, Databricks Connect, and the VS Code extension haven't implemented it**. Databricks Connect uses Databricks OAuth instead: **U2M** for a developer in an IDE, **M2M** for an SP in automation. Not a PAT, which the docs mark legacy.
- **Getting a token by hand:** `az account get-access-token --resource 2ff814a6-3304-4ab8-85cb-cd0e6f879c1d --query accessToken -o tsv`, or the MSAL scope `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default`.
- **First contact through Azure RBAC:** a principal with **Contributor or Owner on the workspace resource** that **isn't yet in the workspace** can call the API with two extra headers:
  - **`X-Databricks-Azure-SP-Management-Token`**: a token for `https://management.core.windows.net/`
  - **`X-Databricks-Azure-Workspace-Resource-Id`**
  
  After that first call it **is a workspace admin**. **Without the headers, Azure RBAC alone is refused**: a plain bearer token from a principal with Contributor but not in the workspace is rejected until the principal is added. After that, `ARM_TENANT_ID`, `ARM_CLIENT_ID`, and `ARM_CLIENT_SECRET` with `DATABRICKS_HOST` authenticate it.

> Exam angles:
> - "ADF calls a Databricks job with no secret to rotate" → **managed identity**, registered as an Entra-managed SP by client ID. Token resource = the AzureDatabricks app ID.
> - "SP has Contributor on the workspace but gets 403 with a bearer token" → not in the workspace yet. **Add it**, or send the **two management-token headers** on the first call.
> - "Which env vars for MSI auth with the CLI/Terraform?" → `ARM_USE_MSI=true` + `ARM_CLIENT_ID` (+ `DATABRICKS_HOST`).

### C. Databricks OAuth, token federation, and unified auth ⚠️

| OAuth U2M (user to machine) | OAuth M2M (machine to machine) | Token federation (**GA August 26, 2025**) |
|---|---|---|
| `databricks auth login --host {workspace-url}` opens the browser, Entra signs you in, and the CLI caches a **one-hour** token (OS-native secure storage since CLI 1.0.0, with a plaintext fallback) | **Client credentials** against `/oidc/v1/token` with `scope=all-apis`. Tokens last **3600 seconds**. | Exchange a **GitHub Actions, Azure DevOps, Kubernetes, or GitLab OIDC token** for a Databricks token. **No stored secret.** |
| Account level: `--host https://accounts.azuredatabricks.net --account-id {account-id}` | **Account-level tokens can call account and workspace APIs.** Scoped OAuth secrets limit what a secret can mint. | **Account-wide** policies (Security → Identity provider setup → Federation policies) or **per SP** (its Credentials & secrets tab). **20 policies each, fixed.** |
| Endpoints `/oidc/v1/authorize` and `/oidc/v1/token` | The client ID is the **SP's application ID** | Azure DevOps: issuer `https://vstoken.dev.azure.com/{org-id}`, audience `api://AzureADTokenExchange` |

**Unified auth: which auth type the CLI and SDKs pick:**

| Auth type | When it's picked | Key variables |
|---|---|---|
| `pat` | Personal access token present (legacy) | `DATABRICKS_HOST`, `DATABRICKS_TOKEN` |
| `oauth-m2m` | Databricks-managed SP | `DATABRICKS_CLIENT_ID`, `DATABRICKS_CLIENT_SECRET` |
| `databricks-cli` | User logged in with `databricks auth login` | profile in `.databrickscfg` |
| `azure-msi` | Managed identity on the host | `ARM_USE_MSI=true`, `ARM_CLIENT_ID` |
| `azure-client-secret` | Entra application with a secret | `ARM_TENANT_ID`, `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET` |
| `azure-cli` | User or service connection logged in with `az login` | `DATABRICKS_HOST` (and `DATABRICKS_AUTH_TYPE=azure-cli` to force it) |
| `github-oidc`, `azure-devops-oidc` (also `env-oidc`, `file-oidc`, `oidc-token`) | CI pipelines with token federation | `DATABRICKS_CLIENT_ID` plus the pipeline's identity token |

> Exam angles:
> - "GitHub Actions deploys bundles, security bans stored secrets" → **token federation** (federation policy on the SP, `github-oidc`).
> - "Developer in an IDE" → **U2M** (`databricks auth login`). "Unattended job" → **M2M**.
> - "One token for account and workspace APIs" → **account-level M2M** token.
> - "Max federation policies" → **20** per account and 20 per SP, not adjustable.

### D. Personal access tokens, discouraged ⚠️

**Legacy, workspace-scoped, and worth policing.** PATs are documented as **legacy**, and Databricks recommends OAuth instead.
- Work only against **a single workspace**, **never account APIs**.
- **Default maximum lifetime: 730 days.**
- Tokens **unused for 90 days are revoked automatically**.
- A user can hold **up to 600 per workspace**.

| Workspace controls | Account controls |
|---|---|
| **Toggle PAT authentication off** on the settings page, **Advanced** tab (Partner Connect integrations still need it on). **No tokens are deleted**, and re-enabling **restores the unexpired ones**. | **Security → Token report**: filter, export, and **revoke tokens account-wide** |
| **Cap lifetime:** `databricks workspace-conf set-status --json '{"maxTokenLifetimeDays": "90"}'` (applies to **new tokens only**. `"0"` reverts to 730.) | **There's no account-level switch that disables PATs in every workspace on Azure.** Police it per workspace. |
| Grant **CAN USE** only to the principals that need tokens. **Since February 23, 2026, revoking CAN USE suspends the user's tokens** without deleting them. | **Scoped PATs** (**Beta since February 18, 2026**) restrict a token to API scopes such as `sql` or `unity-catalog`. **Auto-scoping** (a preview) narrows long-lived tokens to the APIs they used after 30 days. |

> Exam angles:
> - "Disable PATs across all 40 workspaces with one switch" → **not possible on Azure**. Do it per workspace (IaC), and use the Token report to find and revoke.
> - "Set a 90-day max on PATs" → `maxTokenLifetimeDays`. **Existing tokens keep their lifetime.**
> - "PAT auth was turned off then back on. What happened to existing tokens?" → the unexpired ones work again.
> - "Call an account API with a PAT" → can't. Use OAuth.

### Key takeaways

- Databricks-managed SPs with OAuth M2M for Databricks-only callers. Entra-managed SPs when the principal also reaches Azure resources.
- Managed identities register as Entra-managed SPs by client ID. Tokens target resource `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d`.
- Unified auth picks `pat`, `oauth-m2m`, `databricks-cli`, `azure-msi`, `azure-client-secret`, or `azure-cli` from what you set. CI uses token federation with no stored secret.
- Entra tokens last about an hour and shouldn't be minted by hand. Azure RBAC alone doesn't get a principal into a workspace unless it sends the management-token headers or is added to the workspace.
- PATs: workspace-only, 730-day default maximum, auto-revoked after 90 idle days, controlled per workspace and reported at the account.

### Course vs docs

- **Recheck the managed identity tool-support list** before relying on it. The lesson says the Python and Java SDKs haven't implemented managed identity auth. SDK support changes often, so check the [Azure managed identities auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi) page for the current list.
- Fits with 2.1: a **Databricks OAuth secret** (even on an Entra-managed SP) never passes through Entra, so Conditional Access doesn't see it.
- Fits with 2.1's correction on token audiences: Entra tokens use the AzureDatabricks app ID, while federation policies have their own issuer and audience settings.
- Things likely to change: scoped PATs (Beta), PAT auto-scoping (preview), and the February 2026 CAN USE suspension behavior.

### Official references (from the lesson, checked 2026-10-27)

- [Manage service principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals)
- [Azure managed identities auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi)
- [Microsoft Entra service principal auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp)
- [OAuth U2M](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-u2m)
- [OAuth M2M](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-m2m)
- [OAuth token federation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation)
- [Unified auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/unified-auth)
- [Personal access tokens](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat)
- [Databricks Connect cluster config](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/cluster-config)

### ⚡ Quick review

- [ ] Databricks-managed vs Entra-managed SP: where each lives, how each authenticates, when to pick each
- [ ] OAuth secrets per SP, their max lifetime, and the access token lifetime
- [ ] Why does an Entra SP fail Power BI refreshes after about an hour?
- [ ] How do you register a managed identity? User- or system-assigned?
- [ ] Env vars for managed identity auth with the CLI/Terraform. What does `DATABRICKS_AZURE_RESOURCE_ID` need?
- [ ] Contributor on the workspace, not in the workspace: what happens with a plain bearer token? With the two headers?
- [ ] U2M vs M2M vs token federation: when to use each
- [ ] Federation policy limits, and where you create them
- [ ] Which unified-auth type does `ARM_USE_MSI=true` select? `DATABRICKS_CLIENT_ID` + `DATABRICKS_CLIENT_SECRET`?
- [ ] PAT defaults: scope, max lifetime, idle revocation, per-user limit
- [ ] What happens to tokens when PAT auth is toggled off and back on? When the max lifetime changes?
- [ ] Can you disable PATs account-wide on Azure?

---

## 2.4 Storage and Key Vault Integration

Lecture, 12 min. Theme: *wiring ADLS and Key Vault without secrets.*

Objectives: wire ADLS end to end with access connectors, including file events; administer Key Vault-backed secret scopes and know their constraints.

Overlap with S1: the access connector basics, the 4-step storage credential setup, and file events modes are in [S1 1.5 Unity Catalog Setup on Azure](S1-workspace-administration.md#15-unity-catalog-setup-on-azure). Below is what 2.4 adds.

**Key idea:** UC storage and service credentials use an **access connector's managed identity**. **Key Vault-backed secret scopes use the AzureDatabricks enterprise app**, which is a **service principal, not a managed identity**.

### A. Access connector patterns ⚠️

| System-assigned identity | User-assigned identity | Design guidance |
|---|---|---|
| **Born and deleted with the connector.** The **default** when you create one. | **You create it and attach it** to one or more connectors (a connector can carry several, or both kinds) | **Separate connectors (and identities) per environment and per sensitivity tier** to keep the blast radius small |
| Simplest: **one connector per environment or per storage domain** | **Survives connector recreation**, **can be shared**, and **can be granted roles before the connector exists** | The **storage firewall feature for the workspace storage account** needs a connector **created outside the managed resource group** |
| Role assignments target the **connector's identity (its principal ID)** | Storage and service credentials reference the **identity's resource ID as well as the connector's** | **Limit: 1,000 storage and service credentials per metastore, combined** |

**Roles on the connector's identity:**

| Role | Scope | Purpose |
|---|---|---|
| **Storage Blob Data Contributor** | Storage account (**or Delegator on the account plus Contributor on a container**) | Read and write data |
| **Storage Queue Data Contributor** | Storage account | Subscribe to file event notifications |
| **Storage Account Contributor** | Storage account | Let Databricks create the queue and routing automatically |
| **EventGrid Data Contributor** | **Resource group** of the storage account | Let Databricks create the Event Grid subscription |

**File events are on by default.** Since **February 12, 2026**, **new external locations enable file events automatically**.
- **Automatic** mode needs the **three extra roles** (Queue, Storage Account, EventGrid).
- **Provided** mode uses a queue and Event Grid subscription **you create**.
- **Storage Queues exist only on Standard accounts**, so **Premium storage accounts need Provided mode** (same as S1 1.5).
- **File contents never pass through this path, only metadata.**

> Exam angles:
> - "Connector gets deleted and recreated often (IaC), roles keep getting lost" → **user-assigned identity**: it survives recreation and can be pre-granted.
> - "Grant data access to one container only" → **Storage Blob Data Delegator on the account + Contributor on the container** (instead of Blob Data Contributor on the account).
> - "Auto Loader file events on a Premium storage account" → **Provided mode** (no queues on Premium).
> - "How many credentials per metastore?" → **1,000 storage + service credentials combined**.

### B. Through the storage firewall ⚠️

**Reaching a locked-down storage account** (ADLS Gen2 with public network access from selected networks):

| Caller | How it gets through the firewall |
|---|---|
| **Unity Catalog via access connector** (managed identity) | **Trusted service** exception or a **resource instance rule** |
| **Classic compute in your VNet** | **Service endpoint** or **private endpoint** |
| **Serverless compute** | **NSP + `AzureDatabricksServerless` service tag**, or an **NCC private endpoint** |

**Details:**
- **Trusted services:** with *Allow Azure services on the trusted services list* enabled, **any access connector in the tenant** can reach the account. **Tighter:** add a **resource instance rule** for `Microsoft.Databricks/accessConnectors` naming **your** connector, then clear the trusted-services exception.
- **Public network access disabled:** still works for Unity Catalog, but the **trusted-services bypass must be enabled** (`az storage account update --bypass AzureServices`).
- **Classic compute** in an injected VNet reaches the account through a **storage service endpoint** or a **private endpoint**. **Service endpoint policies for storage went GA on February 23, 2026** (default for workspaces created on or after **July 14, 2025**; older workspaces ask the account team).
- **Serverless compute** uses the Section 3 model. **Allowlisting serverless subnet IDs no longer works (you get 403).** Instead: onboard the storage account to a **network security perimeter (NSP) in Transition mode**, allow the regional **`AzureDatabricksServerless`** service tag, and keep the account on **Enabled from selected networks** (not *Secured by Perimeter*). Or use an **NCC private endpoint** rule.

> Exam angles:
> - "Lock the firewall down to just our connector, not every connector in the tenant" → **resource instance rule** for your connector, then **remove the trusted-services exception**.
> - "Public network access disabled, UC still needs access" → keep the **`AzureServices` bypass** on.
> - "Serverless gets 403 after allowlisting its subnets" → subnet allowlisting is gone. Use **NSP (Transition mode) + `AzureDatabricksServerless` tag**, or an **NCC private endpoint**.

### C. Key Vault-backed secret scopes ⚠️

| How they work | Constraints | Vault networking |
|---|---|---|
| **A scope maps to exactly one vault.** Create it at `https://{workspace-url}#secrets/createScope` (**case-sensitive**) or with the CLI, giving the vault's **DNS name and resource ID** (`scope_backend_type AZURE_KEYVAULT`). | The vault must use the **Vault access policy** permission model. **Azure RBAC vaults aren't supported.** | Allow public access from **selected networks** and tick ***Allow trusted Microsoft services to bypass this firewall***, or allow all networks |
| Creating the scope grants the **AzureDatabricks application Get and List** on the vault **through an access policy** | **Anyone with access to the scope can read every secret in the vault.** Isolate with **separate vaults**. | **Limits: 1,000 scopes per workspace, 1,000 secrets per scope, 128 KB per value**, scope and key names up to **128 characters** |
| **Read-only:** secrets are written **in Key Vault**, never through Databricks | Creating the scope needs **Key Vault Contributor, Contributor, or Owner on the vault**, even if Databricks already has access. The API checks the **caller's own** vault access (**UNAUTHENTICATED** otherwise), so **create it signed in as a user who holds the role**. The **Creator** manage principal needs **Premium**. | **Alternatives:** Databricks-backed scopes, **Unity Catalog secrets** (`catalog.schema.secret`, **100 per schema**), and UC external secrets backed by Key Vault (**Beta**) |

**Redaction.** Secret values read with `dbutils.secrets.get` are shown as **`[REDACTED]`** in notebook output. **Only literal values are redacted, not transformations of them.** **Every read is an audit event** in the **`secrets`** service. (The 2.7 demo shows both.)

> Exam angles:
> - "Create a Key Vault-backed scope fails, vault uses Azure RBAC" → **not supported**. Use an **access-policy** vault.
> - "Scope creation returns UNAUTHENTICATED with a service principal / an admin with no vault role" → the caller needs **Key Vault Contributor, Contributor, or Owner on the vault**. Create it as that user.
> - "Team A and team B must not see each other's secrets" → **separate vaults (and scopes)**. Scope ACLs can't split one vault.
> - "Write a secret to a Key Vault-backed scope with the CLI" → can't. **Write in Key Vault.**
> - "Is a base64-encoded secret redacted in output?" → **no**, only the literal value is.

### D. Passthrough is gone, service credentials are here ⚠️

| Credential passthrough | Unity Catalog service credentials |
|---|---|
| **Deprecated from Databricks Runtime 15.0** and **archived** in the docs. **No end-of-support date** published. Replacement: **Unity Catalog storage credentials for data, and grants for people**. | **GA since February 7, 2025**, on **Databricks Runtime 16.2 and above**. Wraps an **access connector** (system- or user-assigned identity) for **non-storage Azure services** such as Key Vault. Governed **per principal** with the **ACCESS** privilege. |
| | In a notebook (Python, and the GA note also lists Scala): `dbutils.credentials.getServiceCredentialsProvider('name')`, then hand the provider to the **Azure SDK client**. |
| | **SQL warehouses can't use one directly.** A **Unity Catalog Python UDF** can carry one onto pro and serverless warehouses. |

**Which one to use:**

| Need | Use |
|---|---|
| Read or write ADLS Gen2 data | **Storage credential** plus an external location or volume |
| Call a non-storage Azure API from a notebook (Key Vault is the documented example) | **Service credential** |
| Fetch an API key or password | **Secret scope** (Key Vault-backed) or a **Unity Catalog secret** |
| Replace legacy credential passthrough | Passthrough delegated the signed-in user's storage credentials. Replace with **UC storage credentials and grants**. |

> Exam angles:
> - "Notebook must call Azure Key Vault / Event Hubs management APIs with no secret" → **UC service credential** + `getServiceCredentialsProvider`.
> - "Use a service credential from a SQL warehouse" → wrap it in a **UC Python UDF**.
> - "Migrate off credential passthrough" → **UC storage credentials + grants**.

### Key takeaways

- Access connectors carry system- or user-assigned identities. Grant Storage Blob Data Contributor, plus the Queue, Storage Account, and EventGrid roles for file events.
- Storage firewalls admit the connector as a trusted service or a resource instance rule. Serverless needs an NSP service tag rule or an NCC private endpoint.
- Key Vault-backed scopes: one vault per scope, access-policy model only, read-only, Get and List for the AzureDatabricks app, created by a user with Contributor-level rights on the vault.
- Credential passthrough is deprecated from DBR 15.0. Storage credentials and grants replace it.
- Service credentials (GA, DBR 16.2+) govern non-storage Azure services per principal through an access connector.

### Course vs docs

- **Event Grid role name, again.** This lesson says **EventGrid Data Contributor** on the resource group. [S1 1.5](S1-workspace-administration.md#15-unity-catalog-setup-on-azure) found most docs pages say **EventGrid EventSubscription Contributor**. Same discrepancy, still unresolved. On an exam, pick whichever Event Grid role the options offer, and recheck the docs.
- **Key Vault and AzureDatabricks app.** Consistent with 2.1: the same app ID gets Key Vault permissions for both **CMK** (wrapKey, unwrapKey) and **secret scopes** (Get, List).
- Things likely to change: file events on by default (Feb 12, 2026), service endpoint policies GA (Feb 23, 2026), UC external secrets backed by Key Vault (Beta).

### Official references (from the lesson, checked 2026-10-27)

- [Azure managed identities for UC](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities)
- [Storage firewall support](https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support)
- [Secrets](https://learn.microsoft.com/en-us/azure/databricks/security/secrets/)
- [Credential passthrough (archived)](https://learn.microsoft.com/en-us/azure/databricks/archive/credential-passthrough/)
- [Service credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-services/service-credentials)
- [Use service credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-services/use-service-credentials)

### ⚡ Quick review

- [ ] System- vs user-assigned identity on a connector: when does each make sense?
- [ ] Why does the workspace storage account firewall feature need a connector outside the managed RG?
- [ ] Credentials per metastore limit
- [ ] The 4 roles and their scopes. What's the container-only alternative to Blob Data Contributor?
- [ ] File events: on by default since when? Automatic vs Provided, and which storage tier forces Provided?
- [ ] Trusted services vs resource instance rule: which is tighter, and why?
- [ ] How does serverless get through a storage firewall now? What stopped working?
- [ ] Key Vault-backed scope: vault permission model, who can create one, what Databricks gets on the vault
- [ ] Secret scope limits (scopes, secrets, value size)
- [ ] What's redacted in notebook output, and what isn't?
- [ ] Credential passthrough status and replacement
- [ ] Service credentials: GA date, DBR version, privilege, how to use from a SQL warehouse

---

## 2.5 Integrating Azure Services

Lecture, 12 min. Theme: *one right auth answer per integration.*

Objectives: connect ADF, Azure DevOps, and Power BI to Databricks; pick the correct auth per integration.

**Summary table** (lesson's closing table, moved up):

| Integration | Identity to use | Where the data flows |
|---|---|---|
| **Azure Data Factory** | **User-assigned managed identity**, Contributor on the workspace | ADF calls the Jobs API |
| **Azure DevOps Git folders** | **Entra ID (same tenant)** or a **DevOps PAT (cross-tenant)** | Workspace pulls and pushes to Repos |
| **Azure DevOps Pipelines** | **Workload identity federation** or **Databricks token federation** | Pipeline deploys bundles |
| **Power BI** | **Viewer's Entra identity (SSO)** or a **Databricks-managed service principal** | Power BI queries a SQL warehouse |
| **Microsoft Purview** | **Purview managed identity** as an Entra-managed service principal | Purview scans UC metadata and lineage |
| **Azure OpenAI** (partner-powered AI features) | **Nothing to configure**: Databricks-managed, governed by the account and workspace setting | Genie Code, Genie Agents, Genie One, and AI-generated comments call Azure OpenAI or Anthropic on Databricks |

### A. Azure Data Factory ⚠️

| Linked service authentication | Activities | Recommendation |
|---|---|---|
| **Managed service identity** (system-assigned) or **User Assigned Managed Identity**: grant the identity **Contributor on the workspace resource** | **Notebook, Jar, and Python** activities on an existing cluster, a pool, or a new job cluster | Define the workload as a **job in a Declarative Automation Bundle**. Orchestrate it from ADF with the **Job activity**. |
| **Access Token** (a PAT) is still offered and **still legacy** | **Databricks Job activity**: runs an **existing job**, including **serverless** jobs, with **job parameters**. **Data Factory only, not Synapse.** Job parameters need **self-hosted IR 5.52.0.0 or later**. | Use a **user-assigned managed identity** registered as an **Entra-managed SP** in the workspace |
| **There's no Entra client-secret option** in the linked service | The Job activity runs on serverless, so the linked service uses the **Serverless** option instead of a cluster | **Keep secrets out of linked services** entirely |

**Lakeflow Jobs is the direction. Orchestrating from ADF is supported.**
- Databricks positions **Lakeflow** (**Lakeflow Connect** for ingestion, **Spark Declarative Pipelines** for transformation, **Lakeflow Jobs** for orchestration) as the unified data engineering platform on Azure, with Lakeflow Jobs as the native orchestrator.
- Orchestrating Databricks jobs **from ADF remains supported**. The Job activity is the bridge while Databricks-centric orchestration moves into Lakeflow Jobs.
- On the Microsoft side, **ADF stays fully supported**, but new innovation goes into **Fabric Data Factory**, which offers a **preview upgrade experience from ADF with no deadline**. So an ADF estate has a platform decision to make either way.

| What Lakeflow Jobs gives you | Migration approach |
|---|---|
| Task DAGs with **if/else and for-each** control flow, retries, timeouts, backfills, and notifications, defined in the UI or in a bundle | **Inventory and classify** ADF pipelines: orchestration of Databricks activities → Lakeflow Jobs task graph. **Copy activities** from SaaS apps, databases, and storage → **Lakeflow Connect**. Anything on a **self-hosted IR** needs a **connectivity plan first** (Section 3). |
| **Schedule, file-arrival, table-update, and continuous triggers**, so data drives the run instead of a polling pipeline | Migrate **domain by domain** with ADF and Lakeflow **running side by side**, compare outputs, then switch the schedule and decommission the ADF pipeline |
| **Serverless** compute, **UC lineage and system tables** for every run, and the workspace identity model: **no integration runtime, no linked service, no PAT** | Ask your Databricks account team what ADF migration assessment and accelerator tooling is available |
| A **Power BI task** (Public Preview) that publishes semantic models at the end of the pipeline | |

> Exam angles:
> - "ADF triggers a Databricks job with no secrets" → **user-assigned MI**, Contributor on the workspace (or registered as an Entra-managed SP), **Job activity**.
> - "ADF linked service with an Entra client secret" → **not an option**. MSI/UAMI or (legacy) access token.
> - "Run a serverless job from Synapse pipelines with the Job activity" → **not supported**. The Job activity is Data Factory only.
> - "Job parameters from ADF fail on a self-hosted IR" → upgrade to **5.52.0.0+**.

### B. Azure DevOps: Git folders and pipelines ⚠️

**Entra ID is enough for same-tenant Azure DevOps.**
- If the DevOps organization is linked to the **same Entra tenant** as the workspace, **Git folders authenticate automatically with your Entra identity**. Set the provider to **Azure DevOps Services** under **Linked accounts** and enter **no token**.
- A **DevOps PAT** is needed **only when the organization is in a different tenant**. The symptom: ***Unable to parse credentials from Azure Active Directory account***.
- **Service principals** use the **Azure DevOps Services (Microsoft Entra ID)** provider with a **federated credential on the Entra app**, and need **Basic access or higher** in the DevOps organization.
- (Recall the 2.1 side effect: a Conditional Access policy on Azure DevOps can break Git folder clones.)

| Pipeline authentication | How | Auth type |
|---|---|---|
| **ARM service connection with workload identity federation** | Run every Databricks CLI command inside **`AzureCLI@2`** with **`useGlobalConfig: true`**. The CLI picks up the Azure CLI login. | `azure-cli` |
| **Databricks token federation** for Azure DevOps | Federation policy: issuer `https://vstoken.dev.azure.com/{org-id}`, audience `api://AzureADTokenExchange`, subject `p://{org}/{project}/{pipeline}`. The pipeline sets **`SYSTEM_ACCESSTOKEN`**. | `azure-devops-oidc` |
| **Self-hosted agent with a managed identity** | Register the identity in the workspace. Contributor on the workspace resource. | `azure-msi` |

**`azure-pipelines.yml`: deploy a bundle with Databricks token federation** (from the lesson):

```yaml
variables:
  DATABRICKS_HOST: https://adb-{workspace-id}.{n}.azuredatabricks.net
  DATABRICKS_AUTH_TYPE: azure-devops-oidc
  DATABRICKS_CLIENT_ID: "{service-principal-application-id}"
steps:
  - script: curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
    displayName: Install Databricks CLI
  - script: |
      databricks bundle validate -t prod
      databricks bundle deploy -t prod
    env:
      SYSTEM_ACCESSTOKEN: $(System.AccessToken)
```

> Exam angles:
> - "Git folder asks for a DevOps PAT, error *Unable to parse credentials from Azure Active Directory account*" → the DevOps org is in **another tenant**. Same tenant needs no token.
> - "Pipeline uses an ARM service connection (WIF), Databricks CLI can't authenticate" → run it inside **`AzureCLI@2`** with **`useGlobalConfig: true`** (`azure-cli` auth).
> - "Azure DevOps pipeline, no service connection, no stored secret" → **Databricks token federation** (`azure-devops-oidc`) with `SYSTEM_ACCESSTOKEN`.

### C. Power BI ⚠️

| Entra ID single sign-on | Service principals | Publish to Power BI workspace |
|---|---|---|
| Desktop and the service sign in with **Microsoft Entra ID**. **DirectQuery reports can run as the viewer's own identity.** | **Client credentials** (Databricks OAuth M2M) in Desktop from the **May 2025 release (2.143.878.0)**. *Databricks Client Credentials* or *Service Principal* (Entra) in the service. | From **Catalog Explorer**: publish tables or a schema as a semantic model in **DirectQuery or Import** mode |
| **Unity Catalog grants then govern what each viewer sees.** No shared service account. | **Entra-managed principals can't refresh past one hour.** Prefer **Databricks-managed** (2.3). | Needs **Premium capacity, PPU, or Fabric capacity**, the **XMLA endpoint read-write**, a **SQL warehouse**, and consent to the **Databricks Dataset Publishing Integration** app |
| **ADBC is the default driver** for new connections since **February 20, 2026** | **PATs remain the legacy option** | **Home tenant only.** A **Power BI task in Jobs** automates refreshes through a Power BI connection in UC. |

**Beyond the connection: the cheat sheet and the newer options**

| Power BI cheat sheet | Migrating reports to AI/BI | Low-latency serving |
|---|---|---|
| **Parameterise the workspace and warehouse** so one report moves between environments. Publish from Catalog Explorer or the Power BI job task instead of hand-building semantic models. | **Genie Code imports** a Power BI template (`.pbit`) or a Tableau workbook with **`/importBI`**, or *Import from Power BI* on the dashboard list page, and builds an **AI/BI dashboard** | **Lakehouse Real-Time (Lakehouse//RT)**, **Beta** at the time of writing: a **serverless warehouse type** for **sub-second reads at high concurrency** (dashboards and apps serving hundreds to thousands of users) |
| **DirectQuery for fact tables and Dual for dimensions** (composite and hybrid models). Prefer **DirectQuery over Import** to keep UC governance and auditability. | Power BI imports use **UC metric views by default**. Tableau imports use dashboard-local metrics by default unless matching UC metric views can be reused. | Your account team enables it for the account, a workspace admin turns on the preview, and **Real-Time** appears as a warehouse type. Desktop reaches it through the **ADBC driver over the Statement Execution API**. The service connects through an **on-premises data gateway**. |
| User-defined or automatic **aggregations**, **incremental refresh**, *Apply all slicers* buttons, *Assume referential integrity*, and DirectQuery parallelism settings (connections per source, simultaneous evaluations, MaxParallelismPerQuery) | **Bulk import** takes **2 to 100 files** from a volume and runs in the background. **Promote the metric views to UC** so later migrations reuse them. | **Read-only SQL** on UC managed tables, materialized views, and metric views. **No ABAC, no CSP, and no serverless egress control yet.** |
| Move transformations **left into gold tables and SQL views** instead of DAX calculated columns. Use **Performance Analyzer** to find the slow visual. | Needs **partner-powered AI features** enabled at account and workspace level (D) | |

> Exam angles:
> - "Each viewer should only see rows UC allows them" → **Entra SSO** with DirectQuery (viewer's identity).
> - "Scheduled refresh as a service account" → **Databricks-managed SP** (M2M). Not an Entra SP (1-hour limit).
> - "Publish to Power BI workspace from Catalog Explorer fails" → check **Premium/PPU/Fabric capacity**, **XMLA read-write**, consent to the **Dataset Publishing Integration** app, and **home tenant**.
> - "Fact table modelling advice" → **DirectQuery for facts, Dual for dimensions**.
> - "Lakehouse//RT with ABAC-protected tables" → **not supported yet**.

### D. Purview, Azure OpenAI, and the rest

**Microsoft Purview (awareness level).**
- Purview registers an **Azure Databricks Unity Catalog** source and scans **metastore, catalogs, schemas, tables, views, columns, and tags**.
- Lineage comes from **`system.access.table_lineage`** and **`column_lineage`**. The **`system.access` schema must be enabled**, and the scanning identity needs **SELECT** on both.
- Auth: **Purview's system-assigned managed identity registered as an Entra-managed SP**, or an Entra SP, or a PAT held in Key Vault. Connects through a **running SQL warehouse**.
- **Purview catalogs what UC governs. It doesn't replace UC grants.**

**Partner-powered AI features: the Azure OpenAI integration behind Genie.**
- **What it is:** an **account and workspace setting** (account console Settings → Feature enablement, with an **Enforce** option; workspace Settings → Advanced) that lets AI assistive features use models **hosted by a partner**. On Azure: **Azure OpenAI service** or **Anthropic on Databricks** (the latter on endpoints inside the Databricks security perimeter).
- **On by default** for every workspace **without the compliance security profile**, and **off by default on CSP workspaces** (Section 3). Changes are **account-level audit events**.
- **What depends on it:** **Genie Agents** (chat and agent mode), **Genie One** chat, **Genie App Builder**, **Genie Code agentic capabilities**, AI-assisted dashboard visualizations, and synthetic data generation are **unavailable with it off**. **LLM judges** need an explicitly selected model. **Genie Code autocomplete** uses a Databricks-hosted model either way. AI-generated comments use Databricks-hosted models when it's off, which **outside the US and EU also needs cross-Geo processing** (the per-workspace *Enforce data processing within workspace Geography for Designated Services* toggle on the Security and compliance tab, **enforced by default only on CSP workspaces**).
- **Azure lifecycle:** the Azure docs describe the account and workspace controls **with no retirement deadline**. The AWS docs announce a removal date, which doesn't apply to Azure unless the Azure page says so.

**ADI Services.** Services Databricks makes available for integration into your Azure Databricks environment: **hosted partner models such as OpenAI and Google Gemini**, served through **Foundation Model APIs pay-per-token** with the standard data residency settings.
- Access needs **ADI Services eligibility**, which the **Databricks account team confirms along with pricing**, plus the separate **Integration with ADI Services** account setting.
- The **Genie Code CLI** lists ADI enablement as a prerequisite. The other Genie features above depend on the **partner-powered AI features** setting instead.
- This explains the S1 1.1 phrase "only ADI Services bill directly" under the Databricks Order with an Azure Commit.

> Exam angles:
> - "Purview shows no lineage for UC tables" → enable the **`system.access` schema** and grant **SELECT** on `table_lineage` and `column_lineage` to the scanning identity. Also needs a **running SQL warehouse**.
> - "Genie Agents unavailable in one workspace" → check **partner-powered AI features** (off by default on **CSP** workspaces, or enforced off at the account).
> - "Turn off Azure OpenAI use everywhere so workspaces can't override" → account console **Feature enablement** with **Enforce**.
> - "What do I configure in Azure to connect Azure OpenAI for Genie?" → **nothing**. Databricks manages it.

### Key takeaways

- ADF: managed identity (user-assigned preferred) with Contributor on the workspace. Use the Job activity to run bundle-defined jobs, serverless included, and plan the move of Databricks-centric orchestration into Lakeflow Jobs.
- Azure DevOps Git folders authenticate with Entra ID automatically in the same tenant. A DevOps PAT is only for cross-tenant organizations.
- Pipelines deploy bundles through workload identity federation (`azure-cli`) or Databricks token federation (`azure-devops-oidc`).
- Power BI: Entra SSO for viewers, Databricks-managed SPs for refreshes, Publish to Power BI workspace from Catalog Explorer. Follow the cheat sheet (DirectQuery plus Dual, aggregations, logic in gold tables), and know `/importBI` into AI/BI dashboards and Lakehouse//RT for low-latency serving.
- Purview scans UC metadata and lineage with its managed identity. Governance stays in UC.
- Partner-powered AI features are the switch behind Genie Agents, Genie One, and Genie Code agentic mode: on by default except under CSP, enforceable at the account. ADI Services is a separate setting with account eligibility requirements.

### Course vs docs

- **S1 1.1 open question resolved:** "ADI Services" is real (hosted partner models via Foundation Model APIs, gated by account-team eligibility and the *Integration with ADI Services* setting). I updated the S1 note to point here.
- Fits with 2.3: the Power BI one-hour limit for Entra-managed SPs, and `azure-devops-oidc` federation with issuer `vstoken.dev.azure.com` and audience `api://AzureADTokenExchange`.
- **ADF linked service "Contributor on the workspace"** is the Azure RBAC first-contact path from 2.3. Registering the identity as an Entra-managed SP in the workspace (the lesson's recommendation) avoids relying on that.
- Things likely to change, a lot: Lakehouse//RT (Beta), the Power BI task in Jobs (Public Preview), Fabric Data Factory upgrade (preview), Genie product names, ADBC as default driver (Feb 20, 2026), and the partner-powered AI dependency list.

### Official references (from the lesson, checked 2026-10-27)

- [Lakeflow Jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/)
- [Git provider access tokens](https://learn.microsoft.com/en-us/azure/databricks/repos/get-access-tokens-from-git-provider)
- [Automate Git with Microsoft Entra](https://learn.microsoft.com/en-us/azure/databricks/repos/automate-with-ms-entra)
- [Azure DevOps auth provider](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/provider-azure-devops)
- [Power BI](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/)
- [Power BI M2M](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/power-bi/m2m)
- [Power BI cheat sheet](https://learn.microsoft.com/en-us/azure/databricks/cheat-sheet/power-bi)
- [Import BI into AI/BI dashboards](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/import-bi)
- [Real-time SQL warehouse](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time)
- [Partner-powered AI features](https://learn.microsoft.com/en-us/azure/databricks/databricks-ai/partner-powered)
- [Databricks Geos](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos)
- [ADF compute linked services](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services)
- [ADF Databricks Job activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-job)
- [ADF Databricks Notebook activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-notebook)
- [Purview: register and scan Azure Databricks UC](https://learn.microsoft.com/en-us/purview/register-scan-azure-databricks-unity-catalog)
- [ADI](https://docs.databricks.com/adi)
- [Genie Code CLI](https://learn.microsoft.com/en-us/azure/databricks/genie-code/genie-code-cli)
- [Upgrade ADF pipelines to Fabric Data Factory](https://learn.microsoft.com/en-us/fabric/data-factory/how-to-upgrade-your-azure-data-factory-pipelines-to-fabric-data-factory)
- [Power BI task in Jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/powerbi)

### ⚡ Quick review

- [ ] ADF linked service: which auth options exist, which is legacy, and which is missing?
- [ ] ADF Job activity: what it runs, where it isn't available, and the self-hosted IR version for job parameters
- [ ] Lakeflow Jobs vs ADF: what's the direction on each side (Databricks, Microsoft)?
- [ ] How do you map ADF pipeline pieces to Lakeflow (orchestration, Copy, self-hosted IR)?
- [ ] Git folders with Azure DevOps: same tenant vs cross-tenant. What's the cross-tenant error?
- [ ] 3 ways an Azure DevOps pipeline authenticates, and the auth type for each
- [ ] Power BI: SSO vs SP. Which SP type, and why?
- [ ] Publish to Power BI workspace: the 4 prerequisites and the tenant limit
- [ ] DirectQuery vs Import vs Dual in the cheat sheet
- [ ] What does Lakehouse//RT not support yet?
- [ ] Purview lineage: which system tables, what permission, what compute?
- [ ] Partner-powered AI features: default on/off, what breaks when off, how to enforce
- [ ] ADI Services vs partner-powered AI features

---

## 2.6 Monitoring, Policy, and Cost Integrations

Lecture, 12 min. Theme: *Azure's second view of everything.*

Objectives: route diagnostic logs to Log Analytics and compare them with system tables; apply Azure Policy built-ins for Databricks.

Azure gives Databricks admins a second view: **diagnostic logs** beside the audit system table, **Azure Policy** beside workspace settings, and **Cost Management** beside billing tables. This lesson covers what each Azure-side integration adds and where it falls short of the Databricks-side source.

Overlap with S1: billing system tables, tag propagation, and Cost Management vs list price are in [S1 1.6 Operating Azure Databricks Estates](S1-workspace-administration.md#16-operating-azure-databricks-estates).

### A. Diagnostic settings and the audit system table ⚠️

**The same audit event in Log Analytics and the audit system table** (lesson diagram):

```mermaid
flowchart LR
    ev["Workspace event<br/>secrets getSecret by amara"]
    diag["Azure diagnostic setting<br/>categories per service"]
    la["Log Analytics<br/>DatabricksSecrets table, KQL"]
    sen["Microsoft Sentinel<br/>rules on the same tables"]
    sys["system.access.audit<br/>SQL, 365 days, account-level too"]
    ev --> diag --> la --> sen
    ev --> sys
```

| Diagnostic settings | `system.access.audit` | What diagnostics don't carry |
|---|---|---|
| **Premium** plan. Destinations: **Log Analytics, a storage account, or Event Hubs**. Events typically land **within 15 minutes**. | **The complete source** (Public Preview): **workspace-level and account-level** events, with `audit_level`, `service_name`, `action_name`, `request_params`, and `response` | **No account-level events at all**: account users and groups, federation policies, network connectivity configurations, budgets, and **every Unity Catalog event** (the `unityCatalog` service logs at account level with `workspace_id = 0`, and the originating workspace is in `request_params.workspace_id`) |
| **One category per workspace-level service**, from the Azure Monitor list for `Microsoft.Databricks/workspaces`: `accounts`, `clusters`, `jobs`, `notebook`, `secrets`, `workspace`, `databrickssql`, `deltaPipelines`, `dbfs`, `instancePools`, `sqlPermissions`, and more | **365-day retention**. Regional for workspace events, global for account events. **Account-level rows carry `workspace_id = 0`.** | The Databricks reference also marks the legacy **`groups`** service and **`clusterPolicies`** as **unavailable through diagnostic settings** |
| Select **resource-specific destination tables** (`--export-to-resource-specific true`). The category-to-table mapping, for example: `DatabricksAccounts`, `DatabricksSecrets`, `DatabricksClusters`, `DatabricksSQL`. | Databricks **recommends it as the primary audit source**, and keeps a copy for up to a year | Request parameters are **truncated at 100 KB**. **Delivery time isn't guaranteed.** |

**Azure CLI: route the important categories to Log Analytics** (from the lesson):

```bash
az monitor diagnostic-settings create --name lakeside-dev-audit \
  --resource /subscriptions/{subscription-id}/resourceGroups/rg-lakeside-dev/providers/Microsoft.Databricks/workspaces/lakeside-dev \
  --workspace /subscriptions/{subscription-id}/resourceGroups/rg-lakeside-ops/providers/Microsoft.OperationalInsights/workspaces/law-lakeside \
  --export-to-resource-specific true \
  --logs '[{"category":"accounts","enabled":true},{"category":"clusters","enabled":true},{"category":"jobs","enabled":true},
          {"category":"notebook","enabled":true},{"category":"secrets","enabled":true},{"category":"workspace","enabled":true},
          {"category":"databrickssql","enabled":true}]'
```

> Exam angles:
> - "Audit Unity Catalog grants in Log Analytics" → **diagnostic settings don't carry UC events**. Use **`system.access.audit`** (filter `service_name = 'unityCatalog'`, workspace in `request_params.workspace_id`).
> - "Track account console changes (users, budgets, NCCs)" → **system table**, not diagnostics.
> - "Diagnostic settings on a Standard-era workspace don't work" → need **Premium**.
> - "Get `DatabricksSecrets` instead of one AzureDiagnostics table" → **resource-specific** destination tables.
> - "Is the audit system table complete? How long is it kept?" → **yes (workspace + account), 365 days**.

### B. Sentinel and SIEM patterns

| Log Analytics to Sentinel | Data federation |
|---|---|
| **There's no Azure Databricks entry in the Sentinel data connector catalog.** Diagnostic settings deliver the `Databricks*` tables into the Log Analytics workspace behind Sentinel, and analytics rules run **KQL** over them. Alert on failed secret reads, cluster policy bypasses, and out-of-hours account logins. | **Sentinel data lake can federate to Unity Catalog tables** through an **Entra service principal** that holds the **Data Reader** privilege preset plus **External Use Schema** on the catalog, with **external data access enabled on the metastore** and the **client secret in Key Vault**. Useful for correlating Databricks-side tables with Sentinel incidents. Limits: the workspace must be **publicly reachable** (private endpoints aren't supported for this path), federation is **read-only**, supports **hybrid (classic) workspaces only**, and a tenant gets **at most 100 connector instances**. |

| Databricks-side alerting | Lakewatch |
|---|---|
| **Jobs or Lakeflow pipelines** reading `system.access.audit` on a schedule can publish filtered security events to **Event Hubs or Service Bus**, and catch the **account-level events that diagnostics never see** | Announced **March 24, 2026**: an **agentic SIEM on the security lakehouse**, built on the lakehouse without moving your data, with automatic **OCSF** normalisation, detection as code, and AI agents for triage and threat hunting. **Private Preview** at the time of writing. It doesn't change the Azure path: Sentinel stays the SOC's view of Microsoft telemetry, and KQL rules on the Databricks tables keep working. |

> Exam angles:
> - "Install the Azure Databricks connector for Sentinel" → **there isn't one**. Use diagnostic settings → Log Analytics → KQL rules.
> - "SOC needs UC / account-level events in Sentinel" → a **scheduled job on `system.access.audit`** pushing to **Event Hubs**, or **Sentinel data lake federation** to UC.
> - "Sentinel federation to a workspace behind Private Link" → **not supported**.

### C. Azure Policy built-ins for Azure Databricks ⚠️

| Built-in definition | Effect options | What it enforces |
|---|---|---|
| *Azure Databricks workspaces should be Premium SKU that supports features like private link, customer-managed key for encryption* | Audit, **Deny**, Disabled | **Tier** |
| *Azure Databricks Workspaces should disable public network access* | Audit, **Deny**, Disabled | `publicNetworkAccess = Disabled` |
| *Azure Databricks Workspaces should use private link* | Audit, Disabled (**no Deny**) | An approved private endpoint connection exists |
| *Configure Azure Databricks Workspaces with private endpoints*; *Configure Azure Databricks workspace to use private DNS zones* | **DeployIfNotExists**, Disabled | **Remediation** for Private Link |
| *Azure Databricks Workspaces should be in a virtual network* | Audit, **Deny**, Disabled | **VNet injection** |
| *Azure Databricks Clusters should disable public IP* | Audit, **Deny**, Disabled | **Secure cluster connectivity** |
| *Resource logs in Azure Databricks Workspaces should be enabled*; *Configure diagnostic settings for Azure Databricks Workspaces to Log Analytics workspace* | **AuditIfNotExists / DeployIfNotExists** | **Diagnostic settings** |

That's **nine built-ins** (two rows hold two definitions each).

**Policy caveats:**
- **There's no built-in policy for customer-managed keys.** CMK is only mentioned in the Premium SKU policy's **title**.
- The managed resource group sits behind the **system deny assignment** from [S1 1.1](S1-workspace-administration.md#11-azure-databricks-service-architecture). It applies to every principal it doesn't exclude, **including the managed identity of an Azure Policy remediation task**. So put tags and policy on the **workspace resource**, and use **Databricks compute tags** for what lives in the managed group.

> Exam angles:
> - "Block creation of workspaces without VNet injection" → *should be in a virtual network* with **Deny**.
> - "Enforce SCC (no public IPs on cluster nodes)" → *Clusters should disable public IP*.
> - "Automatically create private endpoints / DNS for new workspaces" → the **DeployIfNotExists** Private Link policies.
> - "Deny workspaces without a private endpoint" → *should use private link* has **no Deny**. Use *disable public network access* (Deny) instead, or remediate with DINE.
> - "Built-in policy to require CMK" → **none exists**. Custom policy.
> - "Policy remediation fails to tag VMs in the managed RG" → the **deny assignment** blocks it. Tag the workspace / use Databricks compute tags.

### D. Defender, the security baseline, and cost visibility

| Microsoft Defender for Cloud | System tables for cost | Azure Cost Management |
|---|---|---|
| **No Databricks-specific Defender plan exists** | **`system.billing.usage`**: DBUs per SKU with `custom_tags`, `usage_metadata`, `identity_metadata`, and record types for restatements | **The invoice**: Databricks DBU meters beside the VM, disk, storage, and network meters, **after reservations and negotiated rates** |
| Defender surfaces the **Azure Policy definitions above** as recommendations and regulatory compliance findings | **`system.billing.list_prices`** converts DBUs to **list-price** dollars | Group by the propagated default tags (`ClusterId`, `ClusterName`, `Creator`, `JobId`) and your custom tags. A custom key that collides with a default is prefixed **`x_`**, and a VM carries **at most 50 tags**. |
| The **Azure security baseline for Azure Databricks** maps the Microsoft cloud security benchmark to the service. It's flagged as based on an **older benchmark version**. | **Serverless usage policies** (Public Preview) tag serverless workloads that no VM tag can reach | |

> Exam angles:
> - "Turn on Defender for Databricks" → **no such plan**. Defender shows the Policy recommendations.
> - "Actual invoiced cost by team" → **Cost Management** (after discounts) grouped by tags. "DBUs by job at list price" → **`system.billing.usage` × `list_prices`**.

### Key takeaways

- Diagnostic settings (Premium) stream per-service categories to Log Analytics tables named `Databricks{Category}`. `system.access.audit` is the complete source, with account-level events.
- Diagnostics omit account-level events (every Unity Catalog event included), cluster policies, and legacy groups. Ingestion is about 15 minutes and not guaranteed.
- Sentinel has no Databricks connector: use the Log Analytics tables with KQL rules, or federate to Unity Catalog. Lakewatch (Private Preview) is the Databricks-native SIEM option beside it.
- Nine Azure Policy built-ins cover tier, public network access, Private Link, VNet injection, public IPs, and resource logs. None covers CMK.
- Defender has no Databricks plan. Cost is reconciled between Cost Management meters and billing system tables, on tags.

### Course vs docs

- Consistent with [S1 1.6](S1-workspace-administration.md#16-operating-azure-databricks-estates): Cost Management is after discounts, billing tables are list price, `x_` prefix on tag collisions, 50-tag cap.
- Consistent with 2.2: AIM-created identities show up in `system.access.audit` (`autoUserCreation`), which diagnostics wouldn't show since they're account-level.
- `system.access.audit` is labelled **Public Preview** here, yet it's the recommended primary source. Recheck its status.
- Things likely to change: Lakewatch (Private Preview, announced March 24, 2026), Sentinel data lake federation limits (100 instances, classic-only, no private endpoints), serverless usage policies (Public Preview), and the security baseline version.

### Official references (from the lesson, checked 2026-10-27)

- [Audit log delivery](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-log-delivery)
- [Audit log system table](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/audit-logs)
- [Billing system tables](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing)
- [Usage (account settings)](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage)
- [Usage detail tags](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/usage-detail-tags)
- [Azure Monitor: Databricks workspace logs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-logs/microsoft-databricks-workspaces-logs)
- [Sentinel data lake federation setup](https://learn.microsoft.com/en-us/azure/sentinel/datalake/data-federation-setup)
- [Azure Policy built-ins](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-policies)
- [Defender for Cloud recommendations reference](https://learn.microsoft.com/en-us/azure/defender-for-cloud/recommendations-reference-data)
- [Lakewatch](https://www.databricks.com/product/lakewatch)
- [Lakewatch announcement](https://www.databricks.com/company/newsroom/press-releases/databricks-enters-security-market-launch-lakewatch-new-agentic-siem)
- [Audit logs reference](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs)
- [az monitor diagnostic-settings](https://learn.microsoft.com/en-us/cli/azure/monitor/diagnostic-settings)
- [Azure Monitor diagnostic settings](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/diagnostic-settings)

### ⚡ Quick review

- [ ] Diagnostic settings: tier, destinations, latency, and how to get per-category tables
- [ ] Name 3 kinds of events that diagnostics never carry. Where do UC events show up instead?
- [ ] `system.access.audit`: scope, retention, and how to spot account-level rows
- [ ] Why is there no Sentinel connector, and what do you do instead?
- [ ] Sentinel data lake federation to UC: identity, privileges, and 3 limits
- [ ] How do you get account-level security events into a SIEM?
- [ ] Which policy enforces VNet injection? SCC? Which Private Link policy can't Deny?
- [ ] Which policies remediate (DINE)? Is there a CMK built-in?
- [ ] Why can't Azure Policy remediation touch the managed RG?
- [ ] Defender plan for Databricks?
- [ ] Cost Management vs `system.billing.usage`: which is invoiced, which is list price?

---

<!-- Next: 2.7 Demo: Azure Databricks Cloud Integrations -->
