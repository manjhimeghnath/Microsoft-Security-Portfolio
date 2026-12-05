# Lab 20: Microsoft Entra ID Authentication Methods Migration & MFA Enforcement

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Authentication%20Methods%20%26%20MFA-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-methods-manage)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Authentication Methods Migration & MFA Enforcement  
**Objective:** Demonstrate how to manage authentication methods centrally under **Authentication methods > Policies** in **Microsoft Entra ID** (replacing legacy per-user MFA settings and weak/unapproved methods), enforce **Require multifactor authentication** via **Conditional Access** (staged in **Report-only** mode first before **On**, with **break-glass** emergency access accounts excluded), register an MFA method for a test user, and validate sign-in and audit telemetry in **Sign-in Logs**, **Audit Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Centralizing authentication method governance and enforcing **MFA** under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) with **Report-only** staging, **break-glass** exclusions, and full log verification.

---

## Business Requirement

Organizations that still rely on legacy per-user MFA toggles or allow weak/unmanaged authentication methods face inconsistent MFA coverage, higher phishing/fatigue risk, and fragmented policy administration. Customers need centralized **Authentication methods** management in **Microsoft Entra ID** paired with **Conditional Access** MFA enforcement so authentication factors are governed consistently, users register cleanly, and sign-in/audit logs feed **Microsoft Sentinel** for security monitoring.

> [!IMPORTANT]
> **Customer Value:** Consolidates authentication method control in one place, enforces consistent **MFA** on sign-ins without locking out emergency recovery accounts, and provides clear **Sign-in Logs**, **Audit Logs**, and **Microsoft Sentinel** visibility.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, authentication, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with **Authentication methods** policy controls and **Microsoft Entra ID P1** (or P2) for **Conditional Access** MFA policies, plus a standard test user account and mobile/authenticator device.
- [x] **Administrator Access** — **Authentication Policy Administrator**, **Conditional Access Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

Administrators configure enabled authentication methods under **Protection > Authentication methods > Policies** and enforce **Require multifactor authentication** via **Conditional Access** (staged in **Report-only** mode first before switching to **On**, with **break-glass** emergency access accounts excluded). When a scoped test user signs in, **Microsoft Entra ID** verifies their registered MFA factor, grants or blocks access, and streams authentication, policy, and audit events to **Entra Sign-in & Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Test User"]) --> AuthPol["🔐 Entra Auth Methods Policy<br/>Enabled Factors & Registration"]
    AuthPol --> CA{"🛡️ Conditional Access<br/>Require MFA & Exclusions"}
    CA -->|"MFA Satisfied / Report-Only"| App(["☁️ Target App / Cloud Resource"])
    CA -->|"MFA Failed / Denied"| Block(["🚫 Access Blocked"])
    AuthPol --> Logs(["📊 Sign-In & Audit Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style AuthPol fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Configure Authentication Methods & Verify Break-Glass Exclusions
1. Sign in to the **Microsoft Entra admin center** with required administrative privileges, and confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **Protection > Authentication methods > Policies**, review the **Migration** status/settings if applicable, and enable/configure the desired MFA factor (such as **Microsoft Authenticator**) for your test group or **All users**.

### 2. Register MFA Method & Stage Conditional Access Policy in Report-Only Mode First
1. Have the test user sign in to **My Sign-Ins (`https://mysignins.microsoft.com`)** and register an MFA method under **Security info > + Add sign-in method** (such as **Microsoft Authenticator**).
2. Navigate to **Protection > Conditional Access > Policies > + New policy**, scope **Users** to your test group (excluding **break-glass** accounts), select target cloud apps, and set **Grant > Require multifactor authentication**.
3. Save the policy in **Report-only** mode first to inspect evaluation behavior, then switch **Enable policy** to **On** for the test scope.

### 3. Validate MFA Challenge & Sign-In / Audit Telemetry
1. Sign in as the test user to the target cloud application, complete the MFA prompt, and verify access succeeds.
2. Inspect **Sign-in logs** (under **Authentication details** and **Conditional Access**) and **Audit logs** (and **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm the test user has a registered MFA method in **Users > [Test User] > Authentication methods** and satisfies the MFA challenge during sign-in.
- [x] Verify the **Conditional Access** MFA policy was staged in **Report-only** mode first before switching to **On** for the test scope while **break-glass** accounts remain excluded.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** (for MFA method used and **Conditional Access** result) and **Audit logs** (plus **Microsoft Sentinel** if connected).

> [!TIP]
> **Verification Tip:** Open the sign-in event in **Sign-in logs** and check **Authentication details** to confirm which MFA method succeeded and check the **Conditional Access** tab to confirm policy evaluation.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> User cannot register or use an authentication method</summary>
<br>

- Verify the authentication method is **Enabled** for the user's group under **Protection > Authentication methods > Policies** and confirm no conflicting restriction blocks the method or device.

</details>

<details>
<summary><strong>Issue 2:</strong> MFA prompt does not trigger during test sign-in</summary>
<br>

- Confirm the **Conditional Access** policy is set to **On** (not **Report-only** or **Off**), the test user is included and not excluded, and no prior session/claim already satisfied MFA for that context.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during MFA or Conditional Access testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert the restrictive policy to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Lockout & Migration Safeguard:** Always exclude cloud-only **break-glass** emergency access accounts from restrictive policies, test **Conditional Access** MFA policies in **Report-only** mode before switching to **On**, and validate authentication method changes on a pilot group first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Authentication methods > Policies** configuration and **break-glass** exclusions | `![Entra Auth Methods Policy](./images/entra-auth-methods-policy.png)` |
| **Step 2** | **Conditional Access** MFA policy in **Report-only** and **On** states | `![Entra MFA CA Policy](./images/entra-mfa-ca-policy.png)` |
| **Validation** | **Sign-in logs** (**Authentication details** & **Conditional Access**) and **Audit logs** | `![Entra MFA Validation Logs](./images/entra-mfa-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Managing authentication factors centrally under **Authentication methods > Policies** and enforcing **MFA** through **Conditional Access** provides clearer control and consistency than legacy per-user toggles.
- **Key Takeaway 2:** Staging MFA policies in **Report-only** mode first, keeping **break-glass** accounts excluded, and checking **Sign-in / Audit / Sentinel** logs ensures reliable rollout and clear auditability.

---

## References

Microsoft Learn references.

- [Manage authentication methods for Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-methods-manage)
- [Plan a multifactor authentication deployment in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-getstarted)
- [Enable multifactor authentication in Microsoft Entra ID using Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-policy-all-users-mfa)
