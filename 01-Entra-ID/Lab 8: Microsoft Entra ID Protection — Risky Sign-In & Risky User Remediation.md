# Lab 8: Microsoft Entra ID Protection — Risky Sign-In & Risky User Remediation

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-ID%20Protection-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Protection — Risky Sign-In & Risky User Remediation  
**Objective:** Demonstrate how **Microsoft Entra ID Protection** detects and evaluates **Risky Sign-Ins** and **Risky Users**, how **Conditional Access** risk-based policies enforce step-up authentication or access blocks (staged in **Report-only** mode first with **break-glass** exclusions), and how security administrators investigate and remediate/dismiss identity risk in **Entra ID Protection**, **Audit Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Automating risk-driven access responses and structured risk remediation in **Microsoft Entra ID Protection** under **Zero Trust** (*Verify Explicitly* and *Assume Breach*).

---

## Business Requirement

Compromised credentials, anomalous sign-in behavior, leaked credentials, and impossible-travel or unfamiliar-location patterns often occur before an attacker moves laterally. Customers need **Microsoft Entra ID Protection** to evaluate identity risk dynamically, challenge or block risky sign-ins and high-risk users via **Conditional Access**, and give security teams clear investigation and remediation workflows integrated with **Audit Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Dynamically raises access friction or blocks access when identity risk spikes, reduces manual alert lag, and preserves auditable risk detection, remediation, and dismissal records across **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity risk, policy, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P2** licensing enabled (required for Entra ID Protection risk policies, risky user/sign-in reports, and remediation workflows), plus a standard test user account.
- [x] **Administrator Access** — **Security Administrator**, **Conditional Access Administrator**, **Identity Risk Administrator**, or **Global Administrator** permissions, plus at least two excluded **break-glass** emergency access accounts.

---

## Architecture

**Microsoft Entra ID Protection** analyzes sign-in and identity signals to surface **Risky Sign-Ins** and **Risky Users**. When a user signs in, **Conditional Access** evaluates **Sign-in risk** and **User risk** levels (staged via **Report-only** before switching to **On**, with **break-glass** accounts excluded) to require **MFA** / password change or block access. Administrators review **Risky users** and **Risky sign-ins** to confirm compromise, remediate/dismiss risk, and stream risk and audit telemetry to **Entra Audit & Sign-In Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Test User"]) --> RiskEngine{"🔍 Entra ID Protection<br/>Sign-In & User Risk"}
    RiskEngine --> CA{"🛡️ Conditional Access<br/>Risk-Based Policy"}
    CA -->|"Require MFA / Reset"| StepUp(["🔐 Step-Up Auth / Remediation"])
    CA -->|"High Risk / Blocked"| Block(["🚫 Access Blocked"])
    RiskEngine --> Admin(["🛡️ Security Admin<br/>Confirm / Remediate / Dismiss"])
    RiskEngine --> Logs(["📊 Risk, Audit & Sign-In Logs"])
    CA --> Logs
    Admin --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style RiskEngine fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style StepUp fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Admin fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Verify Break-Glass Exclusions & Configure Risk-Based Conditional Access
1. Sign in to the **Microsoft Entra admin center** as a **Security Administrator**, **Conditional Access Administrator**, or **Global Administrator**.
2. Confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
3. Navigate to **Protection > Conditional Access > Policies > + New policy**, scope **Users** to your test group (excluding **break-glass** accounts), select target cloud apps, and configure **Conditions > Sign-in risk** or **User risk** with **Grant > Require multifactor authentication** (or password change/block as appropriate for your lab test).
4. Save the policy in **Report-only** mode first to inspect evaluation behavior, then switch **Enable policy** to **On** for the test scope.

### 2. Review Risky Sign-Ins & Risky Users in ID Protection
1. Navigate to **Protection > ID Protection > Risky sign-ins** and **Protection > ID Protection > Risky users**.
2. Inspect detected risk events, risk levels (`Low`, `Medium`, `High`), risk states (`At risk`, `Confirmed compromised`, `Remediated`, `Dismissed`), and underlying risk detections.

### 3. Remediate or Dismiss Test Identity Risk
1. Select the test user under **Risky users** (or the relevant event under **Risky sign-ins**) to open the investigation details.
2. Perform the appropriate lab action—such as **Confirm user compromised**, **Reset password** / **Require password change**, or **Dismiss user risk** / **Dismiss sign-in risk**—and record the outcome.

---

## Validation

How to verify success.

- [x] Confirm risk-based **Conditional Access** evaluation (first in **Report-only**, then **On** for the test scope) appears in **Sign-in logs** under the **Conditional Access** tab while **break-glass** accounts remain excluded.
- [x] Verify **Risky sign-ins** and **Risky users** reflect accurate risk levels and state transitions (such as `At risk` to `Remediated` or `Dismissed`).
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (for user risk remediation/dismissal and policy/password events) and **Microsoft Sentinel** if connected to confirm complete telemetry.

> [!TIP]
> **Verification Tip:** Check both **Sign-in logs > Conditional Access** (for policy evaluation) and **Audit logs** (for `Confirm user compromised`, `Dismiss user risk`, or password reset events) after each test action.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Risky user or risky sign-in blade shows no entries or features are locked</summary>
<br>

- Confirm **Microsoft Entra ID P2** licensing is assigned on the tenant/users and allow time for risk detections to process and surface in **ID Protection**.

</details>

<details>
<summary><strong>Issue 2:</strong> Risk-based Conditional Access policy does not trigger during test sign-in</summary>
<br>

- Verify the policy is switched from **Report-only** to **On**, the test user is in scope (and not excluded), and the sign-in or user risk level matches the configured condition threshold.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during risk or Conditional Access testing</summary>
<br>

- Sign in using an excluded **break-glass** account and set the restrictive policy back to **Report-only** or clear blocking risk/access settings on the test account.

</details>

> [!WARNING]
> **Avoid Lockouts:** Always exclude **break-glass** emergency access accounts, validate risk policies in **Report-only** mode before enforcement, and avoid locking out active admin accounts during remediation drills.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Risk-based **Conditional Access** policy and **break-glass** exclusions | `![Entra Risk CA Policy](./images/entra-risk-ca-policy.png)` |
| **Step 2** | **ID Protection > Risky sign-ins** and **Risky users** investigation view | `![Entra Risky Users & Sign-Ins](./images/entra-id-protection-risks.png)` |
| **Validation** | Risk state remediation/dismissal and Entra Audit / Sign-in logs | `![ID Protection Validation](./images/entra-risk-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Pairing **Microsoft Entra ID Protection** risk signals with **Conditional Access** automates real-time step-up or block responses when sign-in or user risk rises.
- **Key Takeaway 2:** Following a clear investigation and remediation workflow—backed by **Report-only** testing, **break-glass** exclusions, and **Audit / Sentinel** logs—keeps risk response fast and auditable.

---

## References

Microsoft Learn references.

- [What is Microsoft Entra ID Protection?](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- [How to: Configure and enable risk policies](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
- [How to: Investigate risk](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-investigate-risk)
