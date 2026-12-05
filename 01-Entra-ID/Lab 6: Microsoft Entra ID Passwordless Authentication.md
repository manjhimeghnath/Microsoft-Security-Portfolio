# Lab 6: Microsoft Entra ID Passwordless Authentication (Passkeys / FIDO2 & Authenticator)

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Phishing--Resistant-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Passwordless%20%26%20Passkeys-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-passkeys-fido2)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Passwordless Authentication (Passkeys / FIDO2 & Authenticator)  
**Objective:** Demonstrate how to configure phishing-resistant **Passwordless Authentication** in **Microsoft Entra ID** using **Passkeys (FIDO2)** (including **Passkeys in Microsoft Authenticator** or hardware FIDO2 keys) and **Temporary Access Pass (TAP)** onboarding, enforce **Phishing-resistant MFA** via **Authentication Strengths** and **Conditional Access** (staged in **Report-only** mode with **break-glass** exclusions), and validate sign-in telemetry in **Entra Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Eliminating shared-secret password exposure by replacing passwords with cryptographic, user-verified **Passkeys (FIDO2)** and **Authentication Strengths** under **Zero Trust** (*Verify Explicitly* and *Assume Breach*).

---

## Business Requirement

Passwords remain the primary vector for phishing, credential stuffing, MFA fatigue, and account takeover—even when paired with legacy second factors like SMS or voice calls. Customers need **Microsoft Entra ID Passwordless Authentication** to give users fast, cryptographic sign-ins unlocked locally via biometric or device PIN, onboard users securely without typing a password using a **Temporary Access Pass (TAP)**, and enforce **Phishing-resistant MFA** for privileged or sensitive workloads.

> [!IMPORTANT]
> **Customer Value:** Stops credential phishing at the authentication layer using origin-bound public-key cryptography, improves sign-in usability, and produces auditable authentication strength telemetry in **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment for identity, authentication, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with **Authentication methods** policy management and **Microsoft Entra ID P1** (or P2) where **Conditional Access** Authentication Strengths are enforced, plus a supported passkey authenticator (**Microsoft Authenticator** on iOS/Android, a hardware **FIDO2** security key, or platform passkey).
- [x] **Administrator Access** — **Authentication Policy Administrator**, **Conditional Access Administrator**, or **Global Administrator** permissions, plus a standard test user account and at least two excluded **break-glass** emergency access accounts.

---

## Architecture

During onboarding, an administrator issues a time-bound **Temporary Access Pass (TAP)** so the user can bootstrap and register a **Passkey (FIDO2)** or **Microsoft Authenticator** credential without using a password. On subsequent sign-ins, **Microsoft Entra ID** sends a cryptographic challenge (`nonce`), the authenticator verifies the user locally via biometric or PIN gesture and signs the challenge with its private key, and **Conditional Access** validates **Authentication Strength** (staged via **Report-only** before enforcement, with **break-glass** exclusions) before granting access and streaming telemetry to **Entra Sign-in & Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Admin(["🔑 Admin"]) -->|"Issues Time-Bound TAP"| User(["👤 Test User"])
    User -->|"Registers Credential"| Passkey["📱 Passkey (FIDO2) /<br/>Microsoft Authenticator"]
    Passkey -->|"Signed Challenge + Biometric/PIN"| EntraAuth["🔐 Microsoft Entra ID<br/>WebAuthn / FIDO2 Verification"]
    EntraAuth --> CA{"🛡️ Conditional Access<br/>Authentication Strength"}
    CA -->|"Meets Phishing-Resistant Strength"| App(["☁️ Target App / Portal"])
    CA -->|"Non-Compliant / Denied"| Block(["🚫 Access Blocked"])
    EntraAuth --> Logs(["📊 Auth, Audit & Sign-In Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style Admin fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Passkey fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style EntraAuth fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Enable Passkey (FIDO2) & Temporary Access Pass Policies
1. Sign in to the **Microsoft Entra admin center** as an **Authentication Policy Administrator** or **Global Administrator**.
2. Navigate to **Protection > Authentication methods > Policies**:
   - Select **Passkey (FIDO2)**, enable it for your test security group (or **All users**), review attestation/key settings under **Configure**, and save.
   - Select **Temporary Access Pass**, enable it for your test user/group with a short lifetime (for example, `1` hour), and save.
3. Confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.

### 2. Issue TAP & Register Passwordless Credential
1. Go to **Users > All users > [Test User] > Authentication methods**, click **+ Add authentication method**, select **Temporary Access Pass**, and record the generated pass.
2. In an InPrivate/Incognito session, sign in as the test user to **My Sign-Ins (`https://mysignins.microsoft.com`)** using the **Temporary Access Pass**.
3. Select **Security info > + Add sign-in method**, choose **Passkey** (or **Microsoft Authenticator**), follow the biometric/PIN registration prompts, and complete setup.

### 3. Enforce Phishing-Resistant Authentication Strength via Conditional Access
1. Navigate to **Protection > Conditional Access > Policies** and click **+ New policy**.
2. Scope **Users** to the passwordless test group (excluding **break-glass** accounts) and select target cloud apps.
3. Under **Access controls > Grant**, select **Grant access**, check **Require authentication strength**, and choose **Phishing-resistant MFA**.
4. Save the policy in **Report-only** mode first to confirm evaluation results on test sign-ins, then switch **Enable policy** to **On** and sign in passwordlessly using the registered passkey.

---

## Validation

How to verify success.

- [x] Confirm the test user signs in using only their **Passkey (FIDO2)** / **Microsoft Authenticator** credential and local biometric/PIN without entering a password.
- [x] Verify the registered passkey appears under **Users > All users > [Test User] > Authentication methods** with credential type and registration timestamp.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** under **Authentication details** and **Conditional Access** to confirm **Passkey (FIDO2)** primary + MFA satisfaction and **Phishing-resistant MFA** strength evaluation (and verify ingestion into **Microsoft Sentinel** if connected).

> [!TIP]
> **Verification Tip:** Check the **Authentication details** tab in **Sign-in logs** to verify `Authentication Method = Passkey (FIDO2)` (or `Passwordless phone sign-in`) and confirm `Succeeded = true` with zero password prompts.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Passkey option is unavailable during user registration</summary>
<br>

- Verify **Passkey (FIDO2)** is enabled for the user's group under **Protection > Authentication methods > Policies**.
- Check if **Enforce attestation** or **Key restrictions (AAGUID allow-lists)** in the Passkey policy are blocking the specific authenticator model or synced passkey provider.

</details>

<details>
<summary><strong>Issue 2:</strong> Temporary Access Pass fails or expires before registration completes</summary>
<br>

- Confirm **Temporary Access Pass** is enabled in **Authentication methods > Policies** and check the configured start time, lifetime duration, and **One-time use** flag.

</details>

<details>
<summary><strong>Issue 3:</strong> Conditional Access blocks sign-in when requiring Phishing-resistant MFA</summary>
<br>

- Confirm the user signed in with a supported phishing-resistant credential (**Passkey / FIDO2**, **Windows Hello for Business**, or **Certificate-based authentication**) rather than password + push/TOTP.
- Use an excluded **break-glass** account if an admin is locked out and revert the policy to **Report-only**.

</details>

> [!WARNING]
> **Avoid Lockouts:** Always exclude **break-glass** emergency access accounts and validate **Phishing-resistant MFA** Authentication Strength policies in **Report-only** mode before enforcing them across administrators or broad user populations.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Passkey (FIDO2)** and **Temporary Access Pass** enabled in Authentication methods | `![Passwordless Auth Policies](./images/entra-passwordless-policies.png)` |
| **Step 2** | User **Security info** showing registered Passkey / Authenticator credential | `![Passkey Registration](./images/entra-passkey-registration.png)` |
| **Validation** | Sign-in log **Authentication details** showing passwordless passkey and **Phishing-resistant MFA** | `![Passwordless Sign-In Validation](./images/entra-passwordless-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Pairing **Temporary Access Pass (TAP)** with **Passkeys (FIDO2)** enables end-to-end passwordless onboarding without ever exposing a password during account setup.
- **Key Takeaway 2:** Enforcing **Phishing-resistant MFA** via **Conditional Access Authentication Strengths** prevents downgrade attacks to weaker MFA methods while **Report-only** staging and **break-glass** exclusions protect operational availability.

---

## References

Microsoft Learn references.

- [Authentication methods in Microsoft Entra ID - passkeys (FIDO2)](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-passkeys-fido2)
- [Microsoft Entra authentication overview](https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication)
- [Enable passwordless sign-in with Authenticator](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-passwordless-phone)
