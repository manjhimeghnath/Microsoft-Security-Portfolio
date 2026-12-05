# Lab 5: Microsoft Entra ID Enterprise Application Onboarding, SSO & User Assignment

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Enterprise%20Apps%20%26%20SSO-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Enterprise Application Onboarding, SSO & User Assignment  
**Objective:** Demonstrate how to onboard an enterprise application into **Microsoft Entra ID**, configure **Single Sign-On (SSO)** and **Users and groups** assignment with **Assignment required** enabled, and validate application access, **Conditional Access** evaluation (staged via **Report-only** mode with **break-glass** exclusions), and sign-in/audit logs.

> [!NOTE]
> **Lab Focus:** Onboarding cloud/enterprise applications safely under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) so only assigned users/groups reach the app through centralized **Entra ID** authentication and policy enforcement.

---

## Business Requirement

Organizations adopt dozens of SaaS and custom business applications where unmanaged local logins, shadow IT, or open access create credential risk and compliance blind spots. Customers need structured **Microsoft Entra ID** application onboarding to centralize authentication via **SSO**, restrict app access to explicitly assigned users/groups, enforce **MFA / Conditional Access**, and capture sign-in and audit events for **Microsoft Sentinel** and security operations.

> [!IMPORTANT]
> **Customer Value:** Eliminates disconnected app credentials, enforces explicit user/group assignment before access is granted, and provides centralized sign-in and audit visibility across **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, application, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with enterprise application management, test user/group accounts, and **Microsoft Entra ID P1** (or P2) where Conditional Access policies are evaluated.
- [x] **Administrator Access** — **Application Administrator**, **Cloud Application Administrator**, **Conditional Access Administrator**, or **Global Administrator** permissions, plus a test user/group and at least two excluded **break-glass** emergency access accounts.

---

## Architecture

An assigned user or group initiates access to an onboarded **Enterprise Application** through **Microsoft Entra ID**. **Entra ID** verifies **Assignment required** / group-app assignment, evaluates **Conditional Access** (staged via **Report-only** before enforcement, with **break-glass** accounts excluded), issues **SSO** authentication (such as **SAML** or **OIDC**), and streams sign-in, token, and audit telemetry to **Entra Audit & Sign-In Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Assigned User / Group"]) --> EntraApp["🔐 Entra ID Enterprise App<br/>Assignment & SSO"]
    EntraApp -->|"Unassigned / Denied"| Block(["🚫 Access Blocked"])
    EntraApp --> CA{"🛡️ Conditional Access<br/>MFA & Policy Gate"}
    CA -->|"Permitted"| App(["☁️ Onboarded Application"])
    CA -->|"Denied"| Block
    EntraApp --> Logs(["📊 Audit & Sign-In Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraApp fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Onboard Enterprise Application & Assign Owners/Users
1. Sign in to the **Microsoft Entra admin center** as an **Application Administrator**, **Cloud Application Administrator**, or **Global Administrator**.
2. Navigate to **Entra ID > Enterprise apps > All applications > + New application**, select a gallery or custom app (such as **Microsoft Entra SAML Toolkit** for lab testing), give it a clear name, and create it.
3. Under **Manage > Owners**, assign a dedicated application owner, then open **Manage > Users and groups > + Add user/group** to assign your test user or security group.

### 2. Configure Properties, Assignment Enforcement & SSO
1. Open **Manage > Properties**, confirm **Assignment required?** is set to **Yes** (if restricting access to explicitly assigned users/groups), and save.
2. Open **Manage > Single sign-on**, select the supported SSO mode (such as **SAML** or **OIDC**), configure required URLs/identifiers/claims per the app's setup steps, and save.
3. Verify any related **Conditional Access** policy targeting the application is tested in **Report-only** mode before switching to **On** for the test scope, while keeping **break-glass** emergency access accounts excluded.

### 3. Test SSO Sign-In & Negative Assignment Check
1. Sign in with the **assigned test user** via the **My Apps** portal or SSO test flow and complete authentication/MFA.
2. Test an **unassigned test user** against the application (with **Assignment required? = Yes**) to confirm access is blocked as expected.

---

## Validation

How to verify success.

- [x] Confirm the enterprise application appears under **Enterprise apps > All applications** with owner, user/group assignment, and configured **Single sign-on** settings.
- [x] Verify the **assigned test user** signs in successfully to the application, while an **unassigned user** is denied access when **Assignment required?** is enabled.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** (filtered by the application name) and **Audit logs** (and **Microsoft Sentinel** if connected) to confirm sign-in, token, and policy evaluation records.

> [!TIP]
> **Verification Tip:** Filter **Sign-in logs** by **Application** right after testing both an assigned user and an unassigned user so you can compare allowed vs. denied sign-in details side by side.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Assigned user gets "user is not assigned to the application" error</summary>
<br>

- Confirm the user (or a security group containing the user) is explicitly listed under **Enterprise apps > [App] > Users and groups**, or review **Assignment required?** under **Properties**.

</details>

<details>
<summary><strong>Issue 2:</strong> SSO sign-in fails with configuration, URL, or certificate mismatch</summary>
<br>

- Double-check **Identifier (Entity ID)**, **Reply URL (Assertion Consumer Service URL)**, **Sign-on URL**, and signing certificate/claims in **Single sign-on** against the application's configuration.

</details>

<details>
<summary><strong>Issue 3:</strong> Sign-in blocked by Conditional Access or MFA</summary>
<br>

- Check the **Conditional Access** tab in **Sign-in logs** to see whether a policy is in **Report-only** or **On** mode and verify **break-glass** exclusions are untouched.

</details>

> [!WARNING]
> **Safe Onboarding:** Test new enterprise applications and **Conditional Access** rules on a non-production app and test group first—avoid assigning overly broad groups or enabling strict blocks without **Report-only** validation.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Enterprise application creation, owners, and **Users and groups** assignment | `![Enterprise App Assignment](./images/entra-app-assignment.png)` |
| **Step 2** | **Properties** (`Assignment required?`) and **Single sign-on** configuration | `![Enterprise App SSO Config](./images/entra-app-sso-config.png)` |
| **Validation** | Application sign-in log showing allowed vs. blocked test sign-ins | `![Enterprise App Validation](./images/entra-app-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Pairing explicit **Users and groups** assignments with **Assignment required? = Yes** and centralized **SSO** prevents unauthorized access and simplifies offboarding when group memberships change.
- **Key Takeaway 2:** Validating SSO and **Conditional Access** behavior through application-filtered **Sign-in logs** speeds up troubleshooting and gives clear audit visibility.

---

## References

Microsoft Learn references.

- [Quickstart: Add an enterprise application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal)
- [Enable SAML single sign-on for an enterprise application](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-setup-sso)
- [Plan a single sign-on deployment](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/plan-sso-deployment)
