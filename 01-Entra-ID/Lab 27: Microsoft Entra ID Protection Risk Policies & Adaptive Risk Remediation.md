# Lab 27: Microsoft Entra ID Protection Risk Policies & Adaptive Risk Remediation

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-ID%20Protection-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Protection Risk Policies & Adaptive Risk Remediation  
**Objective:** Demonstrate how to configure separate **Sign-in risk** and **User risk** policies in **Microsoft Entra Conditional Access** backed by **Microsoft Entra ID Protection**, stage both policies in **Report-only** mode first before enabling for a pilot scope while excluding **break-glass** emergency access accounts, and investigate risk detections, risky sign-ins, risky users, and remediation outcomes in **ID Protection**, **Sign-in Logs**, **Audit Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Detecting and remediating identity and sign-in risk dynamically under **Zero Trust** (*Verify Explicitly* and *Assume Breach*) without combining user risk and sign-in risk into a single policy or risking emergency access lockout.

---

## Business Requirement

Attackers routinely use leaked credentials, anonymous proxies, password sprays, or hijacked sessions to compromise accounts without needing to exploit application vulnerabilities. Relying on static authentication alone leaves risky sessions and compromised accounts active until an analyst notices manually. Customers need **Microsoft Entra ID Protection** integrated with **Conditional Access** to evaluate sign-in and user risk levels, enforce adaptive controls (such as MFA/authentication strength, reauthentication, or risk remediation), and stream risk and audit telemetry to **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Automates adaptive response to risky sign-ins and risky users, reduces manual triage overhead, and preserves full risk detection, remediation, and audit visibility across **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity risk, policy, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P2** licensing enabled for **Microsoft Entra ID Protection** risk detections and risk-based **Conditional Access** policies, plus a pilot test user account with registered MFA/authentication methods.
- [x] **Administrator Access** — **Conditional Access Administrator**, **Security Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

**Microsoft Entra ID Protection** analyzes sign-in and identity signals to classify **Sign-in risk** and **User risk** levels, exposing **Risk detections**, **Risky sign-ins**, and **Risky users**. **Conditional Access** evaluates these risk conditions in separate policies (staged via **Report-only** before switching to **On**, with **break-glass** accounts excluded), enforces required controls or remediation, and streams risk, sign-in, and audit events to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    SignIn(["👤 Test User Sign-In"]) --> IDP["🧠 Entra ID Protection<br/>Risk Detections & Risk Levels"]
    IDP --> CA{"🛡️ Conditional Access<br/>Separate Sign-In / User Risk Policies"}
    BreakGlass(["🚨 Break-Glass Accounts<br/>Excluded & Monitored"]) -.->|"Emergency Bypass"| CA
    CA -->|"Satisfied / Report-Only"| App(["☁️ Target Cloud App / Resource"])
    CA -->|"Remediation / Block"| Remediate(["🔒 MFA / Remediation / Block"])
    IDP --> Logs(["📊 Risk, Sign-In & Audit Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style SignIn fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style IDP fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style BreakGlass fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Remediate fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Confirm Break-Glass Exclusions & Review ID Protection Reports
1. Sign in to the **Microsoft Entra admin center** as a **Conditional Access Administrator**, **Security Administrator**, or **Global Administrator**.
2. Confirm at least two cloud-only **break-glass** emergency access accounts are excluded from restrictive policies and monitored by sign-in alerts.
3. Navigate to **Protection > ID Protection** and inspect **Risk detections**, **Risky sign-ins**, and **Risky users** to understand current risk visibility in your tenant.

### 2. Create Separate Sign-In Risk & User Risk Policies in Report-Only Mode First
1. Navigate to **Protection > Conditional Access > Policies > + New policy** and create a **Sign-in risk** policy (keep **User risk** and **Sign-in risk** in separate policies): scope to your pilot test user/group (excluding **break-glass** accounts), select target cloud resources, configure **Conditions > Sign-in risk** for your test risk level(s), set **Grant** / **Session** controls (such as requiring authentication strength/MFA and sign-in frequency), set **Enable policy** to **Report-only** first, and create the policy.
2. Create a second policy for **User risk** following the same pattern: scope to your pilot test user/group (excluding **break-glass** accounts), select target cloud resources, configure **Conditions > User risk** for your test risk level(s), configure **Grant > Require risk remediation** (with authentication strength) and session sign-in frequency as appropriate, and save in **Report-only** mode first before switching **Enable policy** to **On** for the pilot scope.

### 3. Validate Risk Evaluation, Remediation & Telemetry
1. Trigger or simulate a test sign-in or risk scenario on the pilot test account and observe how the policy evaluates (first in **Report-only**, then **On** for the pilot scope).
2. Inspect **ID Protection** (**Risk detections**, **Risky sign-ins**, **Risky users**), **Sign-in logs** (under **Conditional Access** and risk details), and **Audit logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm **Sign-in risk** and **User risk** are configured as separate **Conditional Access** policies (staged in **Report-only** mode first before switching to **On** for the pilot scope) while **break-glass** accounts remain excluded.
- [x] Verify pilot test behavior and risk remediation/access decisions match the configured risk level and grant/session controls.
- [x] Inspect **ID Protection** reports (**Risk detections**, **Risky sign-ins**, **Risky users**), **Sign-in logs**, and **Audit logs** (plus **Microsoft Sentinel** if connected) to confirm risk and audit telemetry are recorded.

> [!TIP]
> **Verification Tip:** Check the **Conditional Access** tab inside **Sign-in logs** for a risky or test sign-in to see which **Sign-in risk** or **User risk** policy evaluated and whether it was **Report-only** or **Applied**.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Risk-based Conditional Access policy shows "Not applied" during testing</summary>
<br>

- Verify **Microsoft Entra ID P2** licensing is active, confirm the policy is in **Report-only** or **On** mode (not **Off**), ensure **User risk** and **Sign-in risk** are not combined into a single policy, and check that the test user/sign-in matches the selected risk level and scope.

</details>

<details>
<summary><strong>Issue 2:</strong> User cannot complete MFA or risk remediation challenge</summary>
<br>

- Confirm the test user has registered an authentication method that satisfies the required authentication strength/MFA before testing enforcement, and check **Sign-in logs** for failure details.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during risk policy testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Risk Policy & Lockout Safeguard:** Keep **User risk** and **Sign-in risk** in separate **Conditional Access** policies rather than combining both conditions in one policy, stage new policies in **Report-only** mode before switching to **On**, and always keep cloud-only **break-glass** emergency access accounts excluded and monitored.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **ID Protection** overview (**Risk detections**, **Risky sign-ins**, **Risky users**) and **break-glass** exclusions | `![Entra ID Protection Reports](./images/entra-idp-reports-breakglass.png)` |
| **Step 2** | Separate **Sign-in risk** and **User risk** **Conditional Access** policies in **Report-only** / **On** states | `![Entra Risk CA Policies](./images/entra-idp-risk-policies.png)` |
| **Validation** | **Sign-in logs** (**Conditional Access** tab), **Audit logs**, and **ID Protection** remediation state | `![Entra ID Protection Validation](./images/entra-idp-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Separating **Sign-in risk** and **User risk** into dedicated **Conditional Access** policies—and staging them in **Report-only** mode before enabling on a pilot scope—gives clearer diagnostics and safer adaptive remediation.
- **Key Takeaway 2:** Pairing **break-glass** exclusions with **ID Protection**, **Sign-in logs**, **Audit logs**, and **Microsoft Sentinel** keeps high-risk account protection both resilient and auditable.

---

## References

Microsoft Learn references.

- [What is Microsoft Entra ID Protection?](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- [Configure risk policies - Microsoft Entra ID Protection](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
- [Microsoft Entra ID Protection risk-based access policies](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-policies)
