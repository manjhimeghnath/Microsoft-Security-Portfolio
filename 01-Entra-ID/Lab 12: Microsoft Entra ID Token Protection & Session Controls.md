# Lab 12: Microsoft Entra ID Token Protection & Session Controls (CAE & Sign-In Frequency)

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Session%20%26%20Token%20Controls-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Token Protection & Session Controls (CAE & Sign-In Frequency)  
**Objective:** Demonstrate how to harden active user and application sessions in **Microsoft Entra ID** using **Conditional Access Session Controls**—including **Token Protection** (sender-constrained / device-bound tokens where supported), **Sign-in frequency**, **Persistent browser session**, and **Continuous Access Evaluation (CAE)** awareness—staged in **Report-only** mode first with **break-glass** emergency access accounts excluded, and verify session evaluation and telemetry in **Sign-in Logs**, **Audit Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Protecting sessions beyond initial sign-in so stolen or replayed tokens cannot be easily reused and session lifetime/revocation stays aligned with **Zero Trust** (*Verify Explicitly* and *Assume Breach*).

---

## Business Requirement

Attackers frequently target active sessions and access/refresh tokens via token theft, adversary-in-the-middle (AiTM) proxies, or lingering browser sessions after a credential or risk state changes. Relying solely on initial sign-in MFA leaves long-lived sessions exposed. Customers need **Microsoft Entra ID** session controls and **Token Protection** to constrain token usage, bound session duration with **Sign-in frequency**, honor near-real-time revocation signals, and monitor session events in **Sign-in Logs**, **Audit Logs**, and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Raises the bar against token replay and session hijacking, enforces predictable re-authentication windows, and maintains full session telemetry for security operations and compliance.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, session policy, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P1** (or P2) licensing enabled for **Conditional Access** session controls and token protection capabilities, plus a test user account, supported client/app, and target cloud application.
- [x] **Administrator Access** — **Conditional Access Administrator** or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

A test user signs in to a target application through **Microsoft Entra ID**. **Conditional Access** evaluates authentication and **Session Controls** (**Token Protection**, **Sign-in frequency**, and **Persistent browser session**), staged via **Report-only** before switching to **On**, with **break-glass** emergency access accounts excluded. Session issuance, re-authentication challenges, and access outcomes stream to **Entra Sign-in & Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Test User & Client"]) --> EntraAuth["🔐 Microsoft Entra ID<br/>Auth & Token Issuance"]
    EntraAuth --> SessCtrl{"🛡️ Conditional Access<br/>Session Controls & Token Protection"}
    SessCtrl -->|"Token Bound & Fresh Session"| App(["☁️ Target App / Resource"])
    SessCtrl -->|"Re-Auth Required / Blocked"| Challenge(["🔄 Re-Auth Challenge / Block"])
    EntraAuth --> Logs(["📊 Sign-In & Audit Logs"])
    SessCtrl --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraAuth fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style SessCtrl fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Challenge fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Verify Break-Glass Exclusions & Prepare Test Scope
1. Sign in to the **Microsoft Entra admin center** as a **Conditional Access Administrator** or **Global Administrator**.
2. Confirm two cloud-only **break-glass** emergency access accounts are excluded from restrictive **Conditional Access** policies and monitored via sign-in alerts.
3. Select a dedicated test user/group and target application/workload supported by your chosen session/token control.

### 2. Configure Conditional Access Session Controls in Report-Only Mode First
1. Navigate to **Protection > Conditional Access > Policies > + New policy** and name the policy (for example, `CA-Session-Token-Protection-Lab`).
2. Scope **Users** to your test group (excluding **break-glass** accounts) and select the target **Cloud apps** / resource.
3. Under **Access controls > Grant**, configure **Grant access** (with **Require multifactor authentication** as appropriate), then open **Session** to configure **Sign-in frequency** (for example, `1` hour for lab testing), **Persistent browser session** (`Never persistent`), and/or **Require token protection for sign-in sessions** (where supported by the target app/client).
4. Save the policy in **Report-only** mode first to review evaluation results, then switch **Enable policy** to **On** for the test scope.

### 3. Test Session Behavior & Re-Authentication Flow
1. Sign in as the test user on a supported client/browser to the target application and complete authentication.
2. Observe session behavior against your configured **Sign-in frequency** / **Token protection** setting and review **Sign-in logs** and **Audit logs**.

---

## Validation

How to verify success.

- [x] Confirm the **Conditional Access** policy evaluates in **Report-only** mode first and then enforces **Session** controls when set to **On** for the test scope while **break-glass** accounts remain excluded.
- [x] Verify expected sign-in or re-authentication behavior on the test client/application without unintended lockouts.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** (under **Conditional Access** and **Authentication details**) and **Audit logs** (plus **Microsoft Sentinel** if connected) to confirm session and policy telemetry.

> [!TIP]
> **Verification Tip:** Check the **Conditional Access** tab in **Sign-in logs** to verify whether the session policy was **Report-only** or **Applied** and inspect the exact session controls evaluated.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Token protection option is unavailable or does not apply to a test app/client</summary>
<br>

- Verify **Microsoft Entra ID P1/P2** licensing and confirm the selected target application and client platform are supported for **Token protection** in **Conditional Access > Session**.

</details>

<details>
<summary><strong>Issue 2:</strong> Frequent re-authentication prompts disrupt user testing</summary>
<br>

- Review the **Sign-in frequency** interval and **Persistent browser session** setting under **Session** controls, and confirm whether **Continuous Access Evaluation (CAE)** or policy conditions are triggering additional prompts.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during session policy testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert the restrictive policy to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Avoid Lockouts & Compatibility Surprises:** Always keep cloud-only **break-glass** accounts excluded, test session and token protection policies in **Report-only** mode first, and verify client/app compatibility before enabling strict session rules broadly.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Conditional Access** policy **Session** controls (**Token protection** / **Sign-in frequency**) and exclusions | `![Entra Session Controls](./images/entra-session-controls.png)` |
| **Step 2** | Policy saved in **Report-only** and toggled to **On** for test scope | `![Entra Session Policy State](./images/entra-session-policy-state.png)` |
| **Validation** | **Sign-in logs** and **Audit logs** confirming session evaluation and sign-in events | `![Entra Session Validation](./images/entra-session-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Combining **Token Protection**, **Sign-in frequency**, and **Continuous Access Evaluation (CAE)** awareness strengthens session security beyond initial authentication—helping limit token replay and stale sessions.
- **Key Takeaway 2:** Staging session policies in **Report-only** mode, maintaining **break-glass** exclusions, and checking **Sign-in / Audit / Sentinel** logs prevents unexpected sign-in friction during rollout.

---

## References

Microsoft Learn references.

- [Microsoft Entra token protection](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection)
- [Configure authentication session management with Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-session-lifetime)
- [Continuous access evaluation in Microsoft Entra](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
