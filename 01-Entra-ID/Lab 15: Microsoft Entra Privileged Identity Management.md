# Lab 15: Microsoft Entra Privileged Identity Management (PIM) — Just-in-Time Role Activation

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Use%20Least%20Privilege%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Privileged%20Identity%20Management-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Privileged Identity Management (PIM) — Just-in-Time Role Activation  
**Objective:** Demonstrate how to assign an **Eligible** Microsoft Entra directory role using **Privileged Identity Management (PIM)**, configure role activation settings (such as required MFA, justification, or approval), perform a time-bound **Just-in-Time (JIT)** activation as a test administrator while keeping **break-glass** emergency access accounts excluded from restrictive policies, and audit role activation and directory changes in **PIM Audit / Entra Audit Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Eliminating standing privileged access under **Zero Trust** (*Use Least Privilege* and *Assume Breach*) by requiring time-bound, verifiable activation for administrative roles.

---

## Business Requirement

Standing **Active** assignments to high-privilege roles (such as **User Administrator**, **Groups Administrator**, or **Conditional Access Administrator**) expose organizations to lateral privilege escalation if an administrator account is compromised. Customers need **Microsoft Entra PIM** to keep privileged roles **Eligible** by default, require step-up verification and business justification upon activation, automatically expire elevated access, and log every activation in **Audit Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Shrinks the window of standing privilege, enforces accountability through justification and time-bound expiration, and provides complete audit telemetry for privileged access reviews and incident response.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity governance, privilege management, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P2** (or Governance) licensing enabled for **Privileged Identity Management (PIM)**, plus a standard test user account with MFA registered.
- [x] **Administrator Access** — **Privileged Role Administrator** or **Global Administrator** permissions to configure role eligibility and settings, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

An administrator assigns a test user an **Eligible** role assignment in **Microsoft Entra PIM** rather than a permanent **Active** assignment. When privileged work is needed, the user requests **Just-in-Time (JIT)** activation with justification and policy/MFA checks (with **Conditional Access** staged in **Report-only** mode first before **On** and **break-glass** accounts excluded). **PIM** grants time-bound active access, expires it automatically after the configured duration, and streams activation and role events to **Entra Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    RoleAdmin(["🔑 Privileged Role Admin"]) --> PIMConfig["🛡️ Entra PIM<br/>Eligible Assignment & Rules"]
    PIMConfig --> EligibleUser(["👤 Eligible User<br/>Requests JIT Activation"])
    EligibleUser --> Gate{"🔐 Activation Check<br/>MFA / Justification / Policy"}
    Gate -->|"Approved / Verified"| ActiveRole(["⚡ Time-Bound Active Role<br/>Auto-Expires"])
    Gate -->|"Denied / Incomplete"| Block(["🚫 Activation Blocked"])
    PIMConfig --> Logs(["📊 PIM & Entra Audit Logs"])
    ActiveRole --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style RoleAdmin fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style PIMConfig fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style EligibleUser fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Gate fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style ActiveRole fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Configure Role Settings & Assign Eligible Role in PIM
1. Sign in to the **Microsoft Entra admin center** as a **Privileged Role Administrator** or **Global Administrator**, and confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **ID Governance > Privileged Identity Management > Microsoft Entra roles > Roles**, select a test role (such as **Groups Administrator**), and under **Settings** configure activation duration (for example, `1` hour), **Require justification on activation**, and **Require Azure MFA on activation** as needed.
3. Under **Assignments > + Add assignments**, assign your test user as **Eligible** (not **Active**) with a defined assignment duration.

### 2. Activate Role Just-in-Time as the Test User
1. Sign in as the test user to **Microsoft Entra PIM** (or **My Roles** in the Entra admin center) and open **My roles > Microsoft Entra roles**.
2. Click **Activate** next to the eligible role, enter a business **Reason / Justification**, complete any required MFA/verification prompt, and submit activation.

### 3. Verify Active Privilege & Audit Trail
1. Confirm the role moves to **Active assignments** for the configured duration and test a permitted scoped action (such as managing a non-privileged test group).
2. Inspect **PIM > Microsoft Entra roles > Audit history** and **Entra ID > Monitoring & health > Audit logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm the test user starts with an **Eligible** role assignment (not permanent **Active**) and transitions to **Active** only after **JIT** activation with justification and required verification.
- [x] Verify **Conditional Access** policies affecting administrative portals/actions are staged in **Report-only** mode first before switching to **On** while **break-glass** accounts remain excluded.
- [x] Inspect **PIM Audit history**, **Entra Audit logs**, and **Sign-in logs** (plus **Microsoft Sentinel** if connected) to confirm eligibility assignment, activation start, and role activity events are recorded.

> [!TIP]
> **Verification Tip:** Check **PIM > Microsoft Entra roles > Audit history** right after activating a role to see both the **Add member to role requested (PIM activation)** and **Add member to role completed** entries.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> PIM blade is locked or role assignment fails</summary>
<br>

- Confirm **Microsoft Entra ID P2** (or Governance) licensing is active on the tenant and verify your account holds **Privileged Role Administrator** or **Global Administrator** permissions.

</details>

<details>
<summary><strong>Issue 2:</strong> User cannot activate an eligible role</summary>
<br>

- Check that the user's **Eligible** assignment has not expired, required MFA methods are registered, and a justification/approver requirement is satisfied.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or privilege testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert restrictive policies to **Report-only** or adjust role/policy scope.

</details>

> [!WARNING]
> **Privilege & Lockout Safeguard:** Keep privileged roles **Eligible** rather than standing **Active** wherever possible, exclude cloud-only **break-glass** emergency access accounts from restrictive policies, and test **Conditional Access** changes in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **PIM** role activation settings and test user **Eligible** role assignment | `![Entra PIM Eligible Role](./images/entra-pim-eligible-role.png)` |
| **Step 2** | **JIT** role activation prompt with justification and active role status | `![Entra PIM JIT Activation](./images/entra-pim-jit-activation.png)` |
| **Validation** | **PIM Audit history** and **Entra Audit logs** confirming role activation | `![Entra PIM Validation Logs](./images/entra-pim-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Shifting roles from standing **Active** assignments to **Eligible** **JIT** activation in **PIM** enforces **Least Privilege** and reduces standing privilege exposure across administrative accounts.
- **Key Takeaway 2:** Pairing **PIM** activation rules with **break-glass** exclusions, **Report-only** **Conditional Access** testing, and **PIM / Audit / Sentinel** logs ensures privileged actions remain both controlled and auditable.

---

## References

Microsoft Learn references.

- [Start using Privileged Identity Management (PIM)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Activate my Microsoft Entra roles in Privileged Identity Management (PIM)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-roles)
- [Configure role settings in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-role-settings)
