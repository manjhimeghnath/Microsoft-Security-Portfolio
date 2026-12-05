# Lab 22: Microsoft Entra ID Security Baseline & Best Practices Hardening

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Security%20Baseline-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-baseline)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Security Baseline & Best Practices Hardening  
**Objective:** Demonstrate how to audit and harden core **Microsoft Entra ID** baseline settings—including **Security Defaults vs. Conditional Access** posture, blocking legacy authentication protocols, enforcing **break-glass** emergency access exclusions and sign-in monitoring, staging **Conditional Access** policies in **Report-only** mode before switching to **On**, and verifying configuration and sign-in telemetry in **Audit Logs**, **Sign-in Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Establishing a clean, auditable **Entra ID** security baseline under **Zero Trust** (*Verify Explicitly*, *Use Least Privilege*, and *Assume Breach*) without leaving legacy authentication gaps or unmonitored emergency accounts.

---

## Business Requirement

Organizations often start with ad-hoc tenant settings, conflicting **Security Defaults** and **Conditional Access** rules, or legacy authentication protocols that bypass modern MFA and risk controls. Attackers exploit legacy protocols and weak baseline defaults to gain initial access or persist in the directory. Customers need a standardized **Microsoft Entra ID** security baseline and best-practices hardening checklist that closes common configuration gaps, protects emergency access, and streams telemetry to **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Eliminates foundational identity misconfigurations and legacy protocol exposure, aligns tenant controls with **Zero Trust** best practices, and maintains auditable configuration and sign-in records in **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity baseline, policy, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P1** (or P2) licensing where **Conditional Access** policies and **Report-only** evaluation are configured (or a test tenant for checking **Security Defaults** state), plus a standard test user account.
- [x] **Administrator Access** — **Security Administrator**, **Conditional Access Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

Administrators review tenant baseline posture (**Security Defaults** vs. **Conditional Access**), verify **break-glass** emergency access exclusions and sign-in alerts, and stage a legacy-authentication/MFA baseline **Conditional Access** policy in **Report-only** mode before switching to **On**. Sign-in attempts, legacy authentication blocks, and baseline changes stream to **Entra Sign-in & Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Admin(["🔑 Security / CA Admin"]) --> Baseline{"🛡️ Entra ID Security Baseline<br/>CA vs. Security Defaults & Legacy Auth"}
    BreakGlass(["🚨 Break-Glass Accounts<br/>Excluded & Monitored"]) -.->|"Emergency Access"| Baseline
    Baseline -->|"Report-Only / Compliant"| App(["☁️ Cloud App / Resource"])
    Baseline -->|"Legacy Auth / Policy Block"| Block(["🚫 Access Blocked"])
    Baseline --> Logs(["📊 Sign-In & Audit Logs"])
    BreakGlass --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style Admin fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Baseline fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style BreakGlass fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Audit Security Defaults & Verify Break-Glass Emergency Accounts
1. Sign in to the **Microsoft Entra admin center** as a **Security Administrator**, **Conditional Access Administrator**, or **Global Administrator**.
2. Navigate to **Entra ID > Overview > Properties > Manage security defaults** and confirm **Security defaults** is set to **Disabled** when managing **Conditional Access** policies directly (note that **Security defaults** and **Conditional Access** should not be relied on simultaneously for conflicting enforcement).
3. Confirm at least two cloud-only **break-glass** emergency access accounts exist, are excluded from restrictive **Conditional Access** policies, and are monitored by sign-in alerts.

### 2. Stage a Baseline Legacy Authentication / MFA Policy in Report-Only Mode First
1. Navigate to **Protection > Conditional Access > Policies > + New policy** and create a baseline policy (for example, `CA-Baseline-Block-Legacy-Auth-Lab`) targeting your test group (excluding **break-glass** accounts) and cloud apps, configuring **Conditions > Client apps** (legacy authentication clients) with **Grant > Block access** (or MFA baseline for test scope).
2. Save the policy in **Report-only** mode first to observe evaluation behavior, then switch **Enable policy** to **On** for the test scope.

### 3. Validate Baseline Posture & Sign-In / Audit Telemetry
1. Run a test sign-in against the scoped application/client and review the policy evaluation result.
2. Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** (checking **Client app** and **Conditional Access** tabs) and **Audit logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm **Security defaults** vs. **Conditional Access** baseline state is clear and two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
- [x] Verify the baseline **Conditional Access** policy was staged in **Report-only** mode first before switching to **On** for the test scope.
- [x] Inspect **Entra Sign-in logs** (including **Client app** and **Conditional Access** evaluation) and **Audit logs** (plus **Microsoft Sentinel** if connected) to confirm baseline and sign-in events are logged.

> [!TIP]
> **Verification Tip:** In **Entra Sign-in logs**, add the **Client app** column to verify whether sign-ins use modern authentication or legacy protocols (such as Exchange ActiveSync, IMAP, POP3, or older auth clients).

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Cannot toggle Security defaults or policy behavior conflicts with Conditional Access</summary>
<br>

- Verify your role permissions (**Security Administrator**, **Conditional Access Administrator**, or **Global Administrator**) and confirm whether **Security defaults** is enabled—when using **Conditional Access** policies, disable **Security defaults** so policies do not overlap unexpectedly.

</details>

<details>
<summary><strong>Issue 2:</strong> Legitimate client or test sign-in is blocked during baseline testing</summary>
<br>

- Check the **Conditional Access** tab and **Client app** field in **Sign-in logs**, or switch the policy back to **Report-only** while verifying client/app compatibility.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during baseline or Conditional Access testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Baseline & Lockout Safeguard:** Never enable broad legacy-auth blocks or new enforcement policies directly in **On** mode without **Report-only** testing first, and always keep cloud-only **break-glass** emergency access accounts excluded and monitored.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Security defaults** status and **break-glass** emergency access exclusions | `![Entra Baseline & Break-Glass](./images/entra-baseline-breakglass.png)` |
| **Step 2** | Baseline **Conditional Access** policy in **Report-only** and **On** states | `![Entra Baseline CA Policy](./images/entra-baseline-ca-policy.png)` |
| **Validation** | **Sign-in logs** (**Client app** & **Conditional Access**) and **Audit logs** | `![Entra Baseline Validation Logs](./images/entra-baseline-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Aligning on **Conditional Access** (with **Security defaults** disabled when managing custom policies), blocking legacy authentication, and maintaining **break-glass** exclusions establishes a clean **Zero Trust** identity baseline.
- **Key Takeaway 2:** Staging baseline changes in **Report-only** mode first and verifying **Sign-in / Audit / Sentinel** logs prevents accidental lockouts and keeps configuration changes auditable.

---

## References

Microsoft Learn references.

- [Security defaults in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Plan a Conditional Access deployment](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access)
- [Emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
