# Lab 7: Microsoft Entra Self-Service Password Reset (SSPR) & Password Protection

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Reduce%20Risk-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-SSPR%20%26%20Password%20Protection-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-policy)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Self-Service Password Reset (SSPR) & Password Protection  
**Objective:** Demonstrate how to configure **Self-Service Password Reset (SSPR)** (authentication methods and registration requirements) alongside **Microsoft Entra Password Protection** (custom banned password list and enforcement mode) in **Microsoft Entra ID**, and validate password reset flows, weak/banned password rejection, and audit telemetry in **Audit Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Reducing help-desk password reset bottlenecks while blocking weak or organization-specific passwords under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*).

---

## Business Requirement

Frequent forgotten-password tickets slow down productivity and burden service desks, while weak or predictable passwords expose accounts to password spray and credential stuffing attacks. Customers need **Microsoft Entra SSPR** so verified users can reset forgotten passwords securely with strong authentication, and **Microsoft Entra Password Protection** to block banned or company-specific weak passwords at change or reset time.

> [!IMPORTANT]
> **Customer Value:** Cuts help-desk password reset overhead, prevents easily guessed or organization-specific weak passwords, and records password reset and policy events in **Entra Audit Logs** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, authentication, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with **SSPR** and **Microsoft Entra Password Protection** (with **Microsoft Entra ID P1** or P2 for custom banned password lists and SSPR group scoping), plus a standard test user account.
- [x] **Administrator Access** — **User Administrator**, **Authentication Policy Administrator**, or **Global Administrator** permissions, plus at least two excluded **break-glass** emergency access accounts.

---

## Architecture

A test user with registered authentication methods initiates a password reset via **SSPR**, verifies identity through configured authentication methods, and submits a new password. **Microsoft Entra ID** evaluates the new password against built-in complexity rules and **Microsoft Entra Password Protection** (custom banned password list and enforcement mode), applies the password change or rejects non-compliant passwords, and streams audit records to **Entra Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Test User"]) --> SSPR["🔑 Entra SSPR Portal<br/>Identity Verification"]
    SSPR -->|"Verified"| PassCheck{"🛡️ Password Protection<br/>Complexity & Banned List"}
    PassCheck -->|"Banned / Weak"| Reject(["🚫 Password Rejected"])
    PassCheck -->|"Compliant"| Reset(["✅ Password Updated"])
    SSPR --> Logs(["📊 Entra Audit Logs"])
    PassCheck --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style SSPR fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style PassCheck fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Reject fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Reset fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Configure SSPR Scope, Methods & Registration
1. Sign in to the **Microsoft Entra admin center** as a **User Administrator**, **Authentication Policy Administrator**, or **Global Administrator**.
2. Navigate to **Protection > Password reset**:
   - Under **Properties**, scope **Self-service password reset enabled** to **Selected** (your test group) or **All**, and verify **break-glass** emergency access accounts remain excluded from restrictive access policies.
   - Under **Authentication methods**, choose the **Number of methods required to reset** (such as `1` or `2` methods) and select allowed methods (such as **Microsoft Authenticator** or email/SMS where permitted).
   - Under **Registration**, require users to register when signing in if not already registered, and save settings.

### 2. Configure Microsoft Entra Password Protection
1. Navigate to **Protection > Authentication methods > Password protection**.
2. Set **Enforce mode** to **Enforced** (or **Audit** first when testing on an existing baseline) and add organization-specific terms to the **Custom banned password list** (for example, company or lab keywords).
3. Save the **Password protection** configuration and ensure the test user has completed SSPR authentication method registration.

### 3. Test Password Reset & Banned Password Enforcement
1. Sign in as the test user to **My Sign-Ins (`https://mysignins.microsoft.com`)** if needed to confirm SSPR registration methods are present.
2. Trigger a password reset via the SSPR reset flow (`https://passwordreset.microsoftonline.com` or the **Can't access your account?** link), complete method verification, attempt a password matching a banned/weak term to confirm rejection, and then set a compliant new password.

---

## Validation

How to verify success.

- [x] Confirm the test user completes **SSPR** verification and updates their password successfully, while banned/weak passwords are rejected.
- [x] Verify the test user signs in with the newly set password and any related **Conditional Access** policy (tested in **Report-only** mode first before **On**) evaluates as expected.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (filtering for `Reset password` / `Change password` / password protection events) and **Microsoft Sentinel** if connected to confirm complete audit records.

> [!TIP]
> **Verification Tip:** Check **Audit logs** right after testing both a rejected password and a successful password reset so you can verify actor, target user, and result details.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> User cannot reset password or is told they are not registered for SSPR</summary>
<br>

- Confirm the user is included in the **Selected** group under **Protection > Password reset > Properties** and has registered at least the required number of authentication methods.

</details>

<details>
<summary><strong>Issue 2:</strong> Banned password is allowed during reset or change</summary>
<br>

- Verify **Enforce mode** is set to **Enforced** rather than **Audit** or **Disabled**, check exact terms in the **Custom banned password list**, and allow time for policy propagation.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or reset testing</summary>
<br>

- Sign in using an excluded **break-glass** account and revert restrictive policies to **Report-only** or adjust SSPR/policy scope.

</details>

> [!WARNING]
> **Avoid Lockouts:** Always keep excluded **break-glass** emergency access accounts active and test **SSPR**, **Password protection**, and **Conditional Access** changes on a non-production test user before broad rollout.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **SSPR** group scope, authentication methods, and registration settings | `![Entra SSPR Settings](./images/entra-sspr-settings.png)` |
| **Step 2** | **Microsoft Entra Password Protection** enforce mode and custom banned password list | `![Entra Password Protection](./images/entra-password-protection.png)` |
| **Validation** | SSPR password reset confirmation and Entra Audit logs showing password events | `![SSPR Validation Logs](./images/entra-sspr-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Combining **SSPR** with **Microsoft Entra Password Protection** empowers users to recover accounts safely while blocking weak or predictable passwords at entry.
- **Key Takeaway 2:** Validating both rejected and successful password resets in **Audit logs**—alongside **break-glass** exclusions and **Report-only** policy staging—keeps identity recovery secure and reliable.

---

## References

Microsoft Learn references.

- [How Microsoft Entra self-service password reset works](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)
- [Eliminate weak passwords using Microsoft Entra Password Protection](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-password-ban-bad)
- [Tutorial: Enable users to unlock their account or reset passwords using Microsoft Entra self-service password reset](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-enable-sspr)
