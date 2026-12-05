# Lab 28: Microsoft Entra ID Application Consent Governance & Enterprise App Onboarding

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-App%20Consent%20Governance-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Application Consent Governance & Enterprise App Onboarding  
**Objective:** Demonstrate how to configure **User consent settings** and **Admin consent requests** in **Microsoft Entra ID** (enforcing **Least Privilege** rather than unrestricted consent to risky permissions), onboard a test **Enterprise Application**, evaluate related **Conditional Access** controls (staged in **Report-only** mode first before **On**, with **break-glass** emergency access accounts excluded), and verify consent, app assignment, and sign-in/audit telemetry in **Entra Audit Logs**, **Sign-in Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Preventing unauthorized OAuth/application permission sprawl and **ILTS** (*Illicit Consent Grant*) attacks under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) while preserving a controlled admin approval path.

---

## Business Requirement

When users can grant broad permissions to arbitrary third-party or newly registered applications unchecked, attackers can abuse consent grants to maintain persistent access to user data without needing a password. Conversely, blocking all requests with no structured approval path pushes users toward shadow workarounds. Customers need **Microsoft Entra ID** application consent settings, **Admin consent workflow** reviews, and enterprise app governance with full visibility in **Audit Logs**, **Sign-in Logs**, and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Reduces illicit consent and over-privileged application exposure, provides a governed admin review flow for requested apps, and records every consent decision and app access event in **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for application consent, enterprise app, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Enterprise applications > Consent and permissions** settings (and **Microsoft Entra ID P1/P2** where **Conditional Access** policies are evaluated), plus a test standard user, an approver/admin account, and a test enterprise application.
- [x] **Administrator Access** — **Application Administrator**, **Cloud Application Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

A test user attempts to sign in to or consent to an **Enterprise Application** in **Microsoft Entra ID**. **Consent and permissions** settings evaluate whether user consent is permitted for low-impact scopes or routed through the **Admin consent workflow** to reviewers/admins, while **Conditional Access** (staged via **Report-only** before **On**, with **break-glass** accounts excluded) governs app access and streams consent, app, sign-in, and audit events to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Test User"]) --> AppAuth(["🔐 Enterprise App Consent Gate<br/>User Consent / Admin Consent Workflow"])
    AppAuth -->|"Approved / Permitted"| App(["☁️ Scoped Enterprise App"])
    AppAuth -->|"Pending / Denied"| Block(["🚫 Consent Blocked / Awaiting Review"])
    CA{"🛡️ Conditional Access<br/>& Break-Glass Exclusions"} -.->|"App Access Policy"| App
    AppAuth --> Logs(["📊 Audit & Sign-In Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style AppAuth fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Confirm Break-Glass Exclusions & Configure Consent Settings
1. Sign in to the **Microsoft Entra admin center** as an **Application Administrator**, **Cloud Application Administrator**, or **Global Administrator**, and verify two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **Enterprise applications > Consent and permissions > User consent settings** and configure a restrictive/governed baseline (such as **Do not allow user consent** or **Allow user consent for selected permission classifications** for low-impact permissions only).
3. Under **Consent and permissions > Admin consent requests**, enable **Users can request admin consent to apps they are unable to consent to** and assign reviewer(s) / expiration duration.

### 2. Onboard Test Enterprise App & Stage Conditional Access in Report-Only Mode First
1. Navigate to **Enterprise applications > All applications > + New application** (or select a dedicated lab enterprise app) and configure user/group assignment as appropriate.
2. If pairing with a **Conditional Access** policy targeting the enterprise app or users (excluding **break-glass** accounts), save it in **Report-only** mode first to inspect evaluation results, then switch **Enable policy** to **On** for the test scope.

### 3. Test Consent Request / Approval & Inspect Telemetry
1. Sign in as the test user to trigger a consent prompt or **Admin consent request** for the test app, review/approve or deny the request as the designated reviewer/admin, and test app access.
2. Inspect **Enterprise applications > Permission grants**, **Microsoft Entra ID > Monitoring & health > Audit logs** (filtering for consent and application events), and **Sign-in logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm **User consent settings** and **Admin consent requests** match your intended **Least Privilege** governance posture and two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies.
- [x] Verify **Conditional Access** evaluation (staged in **Report-only** mode first before **On**) and enterprise app access/consent behavior work as expected for the test scope.
- [x] Inspect **Entra Audit logs** (for consent grants, admin consent requests/approvals, and app assignments) and **Sign-in logs** (plus **Microsoft Sentinel** if connected).

> [!TIP]
> **Verification Tip:** Filter **Audit logs** by `Category = ApplicationManagement` right after submitting or approving an admin consent request to trace the full request, review, and permission grant lifecycle.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> User does not see the request-approval option when blocked from consenting</summary>
<br>

- Verify **Users can request admin consent to apps they are unable to consent to** is enabled under **Consent and permissions > Admin consent requests** and at least one valid reviewer/approver is configured.

</details>

<details>
<summary><strong>Issue 2:</strong> Enterprise app sign-in fails or policy does not apply as expected</summary>
<br>

- Confirm whether **Assignment required?** is enabled on the enterprise app, check whether any related **Conditional Access** policy is in **Report-only** or **On** mode, and inspect **Sign-in logs** and **Audit logs**.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during app or Conditional Access testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Consent & Lockout Safeguard:** Avoid allowing unrestricted user consent to high-privilege or sensitive permissions in production, keep cloud-only **break-glass** emergency access accounts excluded from restrictive policies, and stage **Conditional Access** changes in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Enterprise applications > Consent and permissions** (**User consent** & **Admin consent requests**) | `![Entra Consent Settings](./images/entra-consent-settings.png)` |
| **Step 2** | Test **Enterprise application** assignment and **Report-only** / **On** policy state | `![Entra Enterprise App Setup](./images/entra-enterprise-app-setup.png)` |
| **Validation** | **Entra Audit logs** and **Sign-in logs** confirming consent and app access events | `![Entra Consent Validation Logs](./images/entra-consent-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Restricting direct user consent to high-risk permissions while routing requests through the **Admin consent workflow** enforces **Least Privilege** without cutting off legitimate application requests.
- **Key Takeaway 2:** Pairing consent governance with **break-glass** exclusions, **Report-only** **Conditional Access** staging, and **Audit / Sign-in / Sentinel** telemetry keeps application onboarding secure and auditable.

---

## References

Microsoft Learn references.

- [Configure how users consent to applications - Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent)
- [Configure the admin consent workflow - Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-admin-consent-workflow)
- [Manage enterprise applications in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal)
