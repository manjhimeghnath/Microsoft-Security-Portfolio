# Lab: Microsoft Entra Multi-Factor Authentication (MFA)

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-MFA%20%26%20Auth%20Methods-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods)
[![Lab Status](https://img.shields.io/badge/Lab%20Status-Ready%20for%20Execution-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-getstarted)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Multi-Factor Authentication (MFA)  
**Objective:** Demonstrate how to configure **Microsoft Entra Multi-Factor Authentication (MFA)** and authentication methods, enforce MFA through **Conditional Access**, and validate second-factor verification on user sign-ins while keeping **break-glass** emergency access accounts safely excluded.

> [!NOTE]
> **Lab Focus:** Strengthening *Authentication* ("Who are you?") with **Something You Know** plus **Something You Have / Something You Are** in **Microsoft Entra ID**.

---

## Business Requirement

Password-only sign-ins leave organizations exposed to phishing, credential stuffing, and password spray attacks across cloud applications and remote access. Customers need **Microsoft Entra MFA** to require a second verification factor (such as **Microsoft Authenticator**, **FIDO2 Security Key**, or **Temporary Access Pass** onboarding) so compromised passwords alone cannot grant account access.

> [!IMPORTANT]
> **Customer Value:** Dramatically lowers credential-based compromise risk, supports Zero Trust (*Verify Explicitly*), and produces auditable authentication and sign-in logs for **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity and authentication testing.
- [x] **Microsoft Entra ID** — Tenant configured with authentication methods policy and **Microsoft Entra ID P1** (or P2) where Conditional Access MFA enforcement is applied.
- [x] **Administrator Access** — **Authentication Policy Administrator**, **Conditional Access Administrator**, or **Global Administrator** permissions, plus a standard test user account and two excluded **break-glass** accounts.

---

## Architecture

During sign-in, the user submits primary credentials (**Something You Know**) to **Microsoft Entra ID**, which evaluates **Conditional Access** and triggers a second verification factor (**Something You Have** such as **Microsoft Authenticator** or **FIDO2**, or **Something You Are** such as biometrics via passkey/Windows Hello). Once verified, access proceeds to the target application and records authentication and sign-in telemetry in **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 User"]) --> PrimaryAuth["🔑 Primary Sign-In<br/>(Something You Know)"]
    PrimaryAuth --> CA{"🛡️ Conditional Access<br/>Require MFA"}
    CA -->|"Denied / Failed"| Block(["🚫 Access Denied"])
    CA -->|"MFA Challenge"| SecondFactor["📱 Second Factor<br/>(Authenticator / FIDO2 / Passkey)"]
    SecondFactor --> App(["☁️ Target Application"])
    SecondFactor --> Logs(["📊 Sign-In & Auth Logs"])
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style PrimaryAuth fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style SecondFactor fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Configure Authentication Methods & User Registration
1. Sign in to the **Microsoft Entra admin center** as an **Authentication Policy Administrator** or **Global Administrator**.
2. Navigate to **Protection > Authentication methods > Policies** and enable/configure approved methods (such as **Microsoft Authenticator** or **FIDO2** / **Passkeys**).
3. Ensure the test user has registered an MFA method (or issue a **Temporary Access Pass** for initial setup if needed).

### 2. Create Conditional Access Policy Requiring MFA
1. Go to **Protection > Conditional Access > Policies** and click **+ New policy**.
2. Name the policy clearly (for example, `CA-Lab-TestGroup-RequireMFA`).
3. Under **Assignments**, include the test user/group, select target cloud apps, and **Exclude** emergency access (**break-glass**) accounts.
4. Under **Access controls > Grant**, select **Grant access** and check **Require multifactor authentication** (or select an **Authentication strength**).

### 3. Test & Enforce Policy
1. Save the policy in **Report-only** mode first to verify behavior on test sign-ins, then switch **Enable policy** to **On**.
2. Sign in with the test user on a target application and complete the MFA prompt.

---

## Validation

How to verify success.

- [x] Confirm the test user is prompted for a second factor during sign-in and gains access to the target application after completing MFA.
- [x] Check **Microsoft Entra ID > Monitoring & health > Sign-in logs** under the **Authentication details** and **Conditional Access** tabs to verify MFA satisfaction and policy application.
- [x] Confirm excluded **break-glass** accounts remain unaffected by user MFA prompts and sign-in logs stream to **Microsoft Sentinel** or your log workspace.

> [!TIP]
> **Verification Tip:** Inspect the **Authentication details** tab in **Sign-in logs** to confirm which MFA method succeeded and whether **Conditional Access** satisfied the MFA requirement.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> User is not prompted for MFA during sign-in</summary>
<br>

- Verify the user is included in the **Conditional Access** policy scope and not in an excluded group.
- Check **Sign-in logs** to see if MFA was already satisfied by a prior session or if the policy was still in **Report-only** mode.

</details>

<details>
<summary><strong>Issue 2:</strong> MFA registration or push notification fails</summary>
<br>

- Confirm the method is enabled in **Protection > Authentication methods > Policies** and assigned to the user/group.
- Verify device network connectivity, notification permissions, and time sync on the authenticator device.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during MFA rollout</summary>
<br>

- Sign in using a dedicated **break-glass** account excluded from Conditional Access and revert the policy to **Report-only** or adjust exclusions.

</details>

> [!WARNING]
> **Avoid Lockouts:** Always exclude emergency access (**break-glass**) accounts and validate with a test user before enforcing MFA across all users or administrators.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Authentication methods policy configuration in Entra ID | `![Authentication Methods Policy](./images/mfa-auth-methods.png)` |
| **Step 2** | Conditional Access policy configured with **Require multifactor authentication** | `![Conditional Access MFA Grant](./images/mfa-ca-grant.png)` |
| **Validation** | Sign-in log showing MFA challenge completion and Conditional Access status | `![MFA Sign-In Validation](./images/mfa-signin-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Managing MFA through **Conditional Access** and modern **Authentication methods** policies provides stronger signal control and easier lifecycle management than legacy per-user MFA settings.
- **Key Takeaway 2:** Prioritizing phishing-resistant methods (such as **FIDO2** or passkeys) and maintaining **break-glass** exclusions balances strong security with reliable operations.

---

## References

Microsoft Learn references.

- [Get started with Microsoft Entra multifactor authentication](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-getstarted)
- [Manage authentication methods for Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods)
- [Require MFA for all users with Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-require-mfa)
