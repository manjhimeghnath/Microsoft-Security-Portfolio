# Lab 1: Microsoft Purview Data Classification, Sensitivity Labels & DLP

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Protect%20Data-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Purview](https://img.shields.io/badge/Microsoft%20Purview-Data%20Security%20%26%20Governance-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/purview/)
[![Microsoft Entra ID](https://img.shields.io/badge/Identity%20%26%20Access-Microsoft%20Entra%20ID-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/)

---

## Lab Name & Objective

**Lab Name:** Microsoft Purview Data Classification, Sensitivity Labels & DLP  
**Objective:** Demonstrate how to configure data classification, **sensitivity labels**, and **Data Loss Prevention (DLP)** policies in **Microsoft Purview** to discover, label, and protect sensitive information across users, apps, and cloud data, while reinforcing **Zero Trust** data protection and audit visibility.

> [!NOTE]
> **Lab Focus:** Protecting the **Data** pillar in **Microsoft Purview** by classifying sensitive content, applying persistent labels/protections, and enforcing DLP controls alongside **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Business Requirement

Sensitive customer, financial, intellectual property, and regulated data moves across email, collaboration platforms, cloud storage, and endpoints where traditional network perimeters cannot track it. Customers need **Microsoft Purview** to identify sensitive information automatically or manually, enforce consistent labeling and access restrictions, prevent unauthorized sharing or exfiltration, and maintain compliance audit trails.

> [!IMPORTANT]
> **Customer Value:** Protects sensitive data regardless of where it travels, supports Zero Trust (*Verify Explicitly*, *Use Least Privilege*, and *Assume Breach* for data), and feeds audit/alert telemetry into **Microsoft Purview**, **Microsoft Entra ID**, and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment for lab testing and cloud/logging integration where applicable.
- [x] **Microsoft Entra ID** — Tenant with appropriate **Microsoft Purview** / **Microsoft 365** compliance or information protection licensing and test user identities.
- [x] **Administrator Access** — **Compliance Administrator**, **Purview Data Security** / **Information Protection** / **DLP** administrator, or **Global Administrator** permissions, plus a test user account.

---

## Architecture

Identities authenticated through **Microsoft Entra ID** interact with governed data and cloud/collaboration workloads evaluated by **Microsoft Purview**. **Purview** applies classification/sensitivity labels and **DLP** rules to inspect content, enforce protection or block/warn actions, and emit audit and policy events to **Purview** reporting and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Identity(["👤 User / Entra ID"]) --> Workload(["☁️ Cloud Apps / Data / Files"])
    Workload --> Purview{"🛡️ Microsoft Purview<br/>Labels & DLP Engine"}
    Purview -->|"Allowed / Labeled"| Protected(["🔒 Governed & Labeled Data"])
    Purview -->|"Policy Match / Block"| Blocked(["🚫 Restricted / Warned Action"])
    Purview --> Logs(["📊 Audit & DLP Telemetry"])
    Logs --> Sentinel(["🚨 Microsoft Sentinel & Compliance"])

    style Identity fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Workload fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Purview fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Protected fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Blocked fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Create & Publish a Sensitivity Label
1. Sign in to the **Microsoft Purview portal** with required compliance/information protection permissions.
2. Navigate to **Information protection > Labels** and create a sensitivity label (for example, `Confidential - Lab Test`) with desired marking or access/encryption settings.
3. Publish the label via a **Label policy** scoped to a test user group and save/publish the policy.

### 2. Configure a Data Loss Prevention (DLP) Policy
1. In the **Microsoft Purview portal**, go to **Data loss prevention > Policies** and select **+ Create policy**.
2. Choose a relevant template or custom rule targeting sensitive information types, labels, or conditions, and scope it to test locations/users.
3. Configure policy actions (such as audit, notify user with policy tip, or block/restrict sharing) and set the policy mode (test/simulation first or active for the lab scope).

### 3. Test Data Labeling & DLP Enforcement
1. Sign in as a test user within the published label and DLP policy scope.
2. Apply the sensitivity label and/or perform a test action (such as sharing or transferring sample sensitive test data) to trigger policy evaluation.

---

## Validation

How to verify success.

- [x] Confirm the published sensitivity label appears for the test user and applies expected label markings or protection behavior.
- [x] Verify the **DLP policy** triggers the expected warning, block, or audit action during test activity.
- [x] Check **Microsoft Purview** activity/DLP reports and **Audit** logs (plus **Microsoft Sentinel** if connected) to confirm policy match and event records appear.

> [!TIP]
> **Verification Tip:** Allow time for newly published label policies and DLP rules to propagate to client/service workloads before running validation tests.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Sensitivity label does not appear for the test user</summary>
<br>

- Verify the user is included in the **Label policy** and has required licensing assigned.
- Allow propagation time and refresh/re-sign in to the app or client.

</details>

<details>
<summary><strong>Issue 2:</strong> DLP policy does not trigger on test content</summary>
<br>

- Check location scope, user inclusions/exclusions, sensitive information type/label conditions, and policy mode (simulation vs. enforcement).
- Allow policy sync time and verify test content matches the rule criteria.

</details>

<details>
<summary><strong>Issue 3:</strong> Insufficient permissions to create or view Purview policies/logs</summary>
<br>

- Confirm your account holds appropriate **Microsoft Purview** role group memberships (such as **Compliance Administrator**, **Information Protection**, or **Data Loss Prevention** roles).

</details>

> [!WARNING]
> **Safe Testing:** Use synthetic or non-production lab sample data when testing classification and DLP rules, and scope initial policies to test users before broad rollout.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Sensitivity label and label policy configuration in Microsoft Purview | `![Purview Sensitivity Label](./images/purview-sensitivity-label.png)` |
| **Step 2** | DLP policy rule and enforcement action configuration | `![Purview DLP Policy](./images/purview-dlp-policy.png)` |
| **Validation** | Applied label / DLP policy match and Purview audit/activity log view | `![Purview Validation](./images/purview-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Classifying and labeling sensitive data in **Microsoft Purview** pairs directly with identity and access controls so data protection travels with the content rather than relying only on network location.
- **Key Takeaway 2:** Validating label propagation and DLP conditions on test scopes first prevents false blocks and keeps policy rules aligned with real business workflows.

---

## References

Microsoft Learn references.

- [Microsoft Purview Documentation](https://learn.microsoft.com/en-us/purview/)
- [Learn about sensitivity labels in Microsoft Purview](https://learn.microsoft.com/en-us/purview/sensitivity-labels)
- [Learn about data loss prevention in Microsoft Purview](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp)
