# Lab 10: Microsoft Entra ID Application Consent & Permission Governance

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Consent%20%26%20App%20Governance-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-admin-consent-workflow)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Application Consent & Permission Governance  
**Objective:** Demonstrate how to restrict unrestricted user consent to risky permissions in **Microsoft Entra ID**, enable and configure the **Admin Consent Workflow** (reviewers and expiration/settings), process a test consent request, and audit consent grants and approvals in **Audit Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Preventing risky OAuth/application permission grants and shadow app sprawl under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) while preserving a controlled approval path for legitimate apps.

---

## Business Requirement

If users can freely grant applications broad Microsoft Graph or directory permissions, malicious or over-privileged third-party apps can gain persistent access to organizational data even when MFA is enabled. Conversely, blocking all user consent without an approval path slows down legitimate business requests. Customers need **Microsoft Entra ID** user consent restrictions and the **Admin Consent Workflow** so risky permissions require formal review, approved apps are audited, and security teams maintain visibility across **Audit Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Reduces OAuth/consent attack surface and shadow application sprawl, enforces **Least Privilege** on delegated permissions, and creates a clear audit trail for every consent request, approval, or denial.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, application consent, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with **User consent settings** and **Admin consent requests** settings, plus a non-admin test user account and a test application/service principal.
- [x] **Administrator Access** — **Application Administrator**, **Cloud Application Administrator**, **Privileged Role Administrator**, or **Global Administrator** permissions, plus a designated consent reviewer account and at least two excluded **break-glass** emergency access accounts.

---

## Architecture

A non-admin user attempts to sign in or consent to an application requesting permissions that exceed baseline user consent rules. **Microsoft Entra ID** blocks unapproved self-consent and routes a request through the **Admin Consent Workflow** to assigned reviewers. Once reviewed and approved (or denied), **Entra ID** records the permission grant or rejection, evaluates any related **Conditional Access** policies (staged via **Report-only** before enforcement, with **break-glass** exclusions), and streams audit and sign-in telemetry to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Test User"]) --> AppConsent{"🔐 Entra ID Consent Gate<br/>User Consent & Admin Workflow"}
    AppConsent -->|"Blocked / Pending Review"| Reviewer(["🛡️ Designated Reviewer<br/>Approve / Deny"])
    Reviewer -->|"Approved"| Grant(["✅ Permission Granted &<br/>Service Principal Created"])
    Reviewer -->|"Denied"| Deny(["🚫 Request Denied"])
    AppConsent --> Logs(["📊 Audit & Sign-In Logs"])
    Reviewer --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style AppConsent fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Reviewer fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Grant fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Deny fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Configure User Consent & Admin Consent Workflow Settings
1. Sign in to the **Microsoft Entra admin center** as a **Global Administrator**, **Cloud Application Administrator**, or **Privileged Role Administrator**.
2. Navigate to **Enterprise applications > Consent and permissions > User consent settings**, select a restricted option (such as **Allow user consent for apps from verified publishers, for selected permissions** or **Do not allow user consent** per your lab test), and save.
3. Navigate to **Enterprise applications > Consent and permissions > Admin consent requests**, enable **Users can request admin consent to apps they are unable to consent to**, assign your test **Reviewer** user/group, set request expiration/reminders as desired, and save.
4. Confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.

### 2. Submit a Test Admin Consent Request
1. Sign in as your non-admin **test user** and initiate consent/sign-in to a test application requesting permissions above the allowed user consent threshold.
2. When prompted that admin approval is required, enter a justification and submit the **Admin consent request**.

### 3. Review & Approve (or Deny) the Request
1. Sign in as the designated **Reviewer** (or open **Enterprise applications > Admin consent requests > My pending** / **All**) and locate the submitted test request.
2. Inspect the requested permissions and justification, then **Approve** (or **Deny**) the request.

---

## Validation

How to verify success.

- [x] Confirm the non-admin test user is blocked from self-granting restricted permissions and can submit an **Admin consent request** with justification.
- [x] Verify the designated **Reviewer** sees the pending request and that approving it provisions/updates the enterprise application's permission grants (or denying it blocks access).
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (for admin consent request, approval/denial, and `Consent to application` events) and **Sign-in logs** (plus **Microsoft Sentinel** if connected).

> [!TIP]
> **Verification Tip:** Filter **Audit logs** by `Category = ApplicationManagement` right after approving or denying a consent request to see the exact sequence of request, approval, and permission grant events.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> User does not see the option to request admin consent</summary>
<br>

- Confirm **Users can request admin consent to apps they are unable to consent to** is set to **Yes** under **Enterprise applications > Consent and permissions > Admin consent requests** and allow time for policy propagation.

</details>

<details>
<summary><strong>Issue 2:</strong> Reviewer cannot view or approve pending consent requests</summary>
<br>

- Verify the reviewer is listed under **Selected users who can review** (or is a member of an assigned reviewer group) and holds sufficient directory/application review permissions.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or consent testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Permission Review Caution:** Review requested scopes carefully before approving consent—avoid granting broad directory read/write or full mailbox/files permissions without verifying necessity, and always keep **break-glass** accounts excluded from restrictive policies.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **User consent settings** and **Admin consent requests** reviewer configuration | `![Entra Consent Settings](./images/entra-consent-workflow-settings.png)` |
| **Step 2** | User consent request prompt and reviewer approval/denial blade | `![Entra Consent Review](./images/entra-consent-review.png)` |
| **Validation** | Enterprise app permissions and Entra Audit logs showing consent events | `![Entra Consent Validation](./images/entra-consent-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Restricting raw user consent while enabling the **Admin Consent Workflow** creates a practical balance between security and usability—blocking risky permissions by default while routing legitimate requests to accountable reviewers.
- **Key Takeaway 2:** Auditing consent requests, permission grants, and sign-in telemetry in **Entra Logs** and **Microsoft Sentinel** gives clear visibility into third-party and custom application access.

---

## References

Microsoft Learn references.

- [Configure the admin consent workflow](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-admin-consent-workflow)
- [Configure how users consent to applications](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent)
- [Manage application consent experiences](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-application-consent-experiences)
