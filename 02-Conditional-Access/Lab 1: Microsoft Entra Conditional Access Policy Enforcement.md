# Lab 1: Microsoft Entra Conditional Access Policy Enforcement

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Conditional%20Access-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
[![Lab Status](https://img.shields.io/badge/Lab%20Status-Ready%20for%20Execution-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Conditional Access Policy Enforcement  
**Objective:** Demonstrate how to design, test in **Report-only** mode, and enforce a **Microsoft Entra Conditional Access** policy that evaluates identity, device, and location signals to require **MFA** or block high-risk/uncompliant access while preserving **break-glass** emergency access.

> [!NOTE]
> **Lab Focus:** Enforcing signal-driven **Grant Controls** and **Session Controls** in **Microsoft Entra ID** without locking out administrators or disrupting legitimate sign-ins.

---

## Business Requirement

Organizations with remote users, cloud SaaS apps, and hybrid identities cannot rely solely on perimeter firewalls or passwords alone. Customers need **Conditional Access** to evaluate risk and context on every access request, require stronger authentication (such as **MFA** or phishing-resistant methods) on sensitive apps or risky sign-ins, block legacy authentication or high-risk locations, and maintain auditable access governance.

> [!IMPORTANT]
> **Customer Value:** Reduces account takeover risk, enforces Zero Trust (*Verify Explicitly* and *Use Least Privilege*), and centralizes sign-in and policy evaluation telemetry in **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment for identity and security lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P1** (or P2) licensing enabled for Conditional Access policies.
- [x] **Administrator Access** — **Conditional Access Administrator** or **Global Administrator** permissions to create/manage policies, plus at least two excluded **break-glass** emergency access accounts and a non-admin test user account.

---

## Architecture

During a sign-in attempt, **Microsoft Entra ID** authenticates the user and passes context signals (**User/Group**, **Target Cloud App**, **Device State**, **Location**, and **Risk**) to the **Conditional Access** policy engine. Depending on policy evaluation, access is **Blocked**, allowed after **Grant Controls** (such as **MFA** or compliant device), or governed via **Session Controls** (such as sign-in frequency or **Continuous Access Evaluation**), with all outcomes written to **Entra Sign-In & Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 User / Device"]) --> EntraID["🔐 Entra ID Sign-In"]
    EntraID --> CA{"🛡️ Conditional Access<br/>Signals & Policy Engine"}
    CA -->|"Block"| Deny(["🚫 Access Denied"])
    CA -->|"Grant Controls<br/>(MFA / Compliant Device)"| Session(["🔒 Session Controls<br/>Token Lifetime / CAE"])
    Session --> App(["☁️ Target Cloud App"])
    CA --> Logs(["📊 Sign-In & Audit Logs"])
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraID fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Deny fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Session fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Prepare Break-Glass Exclusions & Test Scope
1. Sign in to the **Microsoft Entra admin center** as a **Conditional Access Administrator** or **Global Administrator**.
2. Verify two cloud-only **emergency access (break-glass)** accounts are excluded from restrictive policies and monitored via sign-in alerts.
3. Create or identify a dedicated **test user group** and a target **cloud application** (such as Microsoft 365 or a test enterprise app) for controlled lab validation.

### 2. Create & Test Policy in `Report-only` Mode
1. Navigate to **Protection > Conditional Access > Policies** and click **+ New policy**.
2. Name the policy clearly (for example, `CA-Lab-TestGroup-RequireMFA-CloudApps`).
3. Configure **Assignments**:
   - **Users:** Include the test group and **Exclude** break-glass accounts.
   - **Target resources:** Select target cloud apps.
   - **Conditions:** Configure relevant signals (such as device platforms, locations, or client apps).
4. Configure **Access controls**:
   - Under **Grant**, select **Grant access** and check **Require multifactor authentication** (and configure **Session** controls if needed).
5. Set **Enable policy** to **Report-only** and click **Create**.

### 3. Validate Report-Only Logs & Switch Policy to `On`
1. Sign in with the test user account to trigger policy evaluation without blocking.
2. Go to **Monitoring & health > Sign-in logs**, select the test sign-in event, and open the **Conditional Access** tab to confirm the policy appears under **Report-only** with the expected result.
3. Once verified with zero unintended impact, open the policy, switch **Enable policy** from **Report-only** to **On**, and save.

---

## Validation

How to verify success.

- [x] Confirm the test user is prompted for **MFA** (or blocked when matching a block rule) when accessing the target cloud app with the policy set to **On**.
- [x] Check **Microsoft Entra ID > Monitoring & health > Sign-in logs** under the **Conditional Access** tab to verify `Applied` status and accurate **Grant** / **Session** evaluation.
- [x] Confirm excluded **break-glass** accounts are not unexpectedly blocked and sign-in/audit logs flow to **Microsoft Sentinel** or your log workspace.

> [!TIP]
> **Verification Tip:** Compare **Conditional Access (Report-only)** results against **Conditional Access** results on live sign-ins so you can confirm parity before expanding scope to broader user groups.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Policy shows as "Not applied" in Sign-in logs</summary>
<br>

- Verify the test user is in an **included** group and not in an **excluded** group (such as break-glass or exemption groups).
- Check that the accessed application matches **Target resources** and any **Conditions** (platforms, locations, client apps) are met.

</details>

<details>
<summary><strong>Issue 2:</strong> User cannot complete MFA prompt or gets locked out</summary>
<br>

- Confirm the user has an active, registered authentication method in **Authentication methods**.
- Use an excluded **break-glass** account to adjust the policy back to **Report-only** or add a temporary exclusion while resolving the issue.

</details>

<details>
<summary><strong>Issue 3:</strong> Legacy clients bypass MFA expectations</summary>
<br>

- Ensure **Other clients** (legacy authentication protocols) are explicitly addressed with a **Block access** policy where appropriate.

</details>

> [!WARNING]
> **Avoid Lockouts:** Never apply a new **Block access** or strict **Grant control** policy directly in **On** mode to all users or Global Administrators without **Report-only** testing and break-glass exclusions.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Conditional Access policy configuration in `Report-only` mode | `![Conditional Access Report-Only](./images/ca-report-only.png)` |
| **Step 2** | Sign-in log `Conditional Access` tab showing policy evaluation | `![Sign-In Log CA Tab](./images/ca-signin-log.png)` |
| **Validation** | Policy enabled in `On` mode with successful MFA challenge | `![Conditional Access Enforced](./images/ca-enforced.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Running new policies in **Report-only** mode first exposes edge cases across apps, devices, and locations before users experience blocks or prompts.
- **Key Takeaway 2:** Maintaining **break-glass** exclusions and clear naming conventions prevents administrative lockouts and simplifies policy audits over time.

---

## References

Microsoft Learn references.

- [Plan a Conditional Access deployment](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access)
- [Conditional Access policy in report-only mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
- [Emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
