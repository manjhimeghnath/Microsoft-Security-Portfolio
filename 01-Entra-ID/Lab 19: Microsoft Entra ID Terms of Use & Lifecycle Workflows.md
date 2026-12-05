# Lab 19: Microsoft Entra ID Terms of Use & Lifecycle Workflows

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Terms%20of%20Use%20%26%20Lifecycle-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/terms-of-use)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Terms of Use & Lifecycle Workflows  
**Objective:** Demonstrate how to create a **Terms of Use** policy in **Microsoft Entra ID** and pair it with **Conditional Access** (staged in **Report-only** mode first before **On**, with **break-glass** emergency access accounts excluded) alongside a **Lifecycle Workflow** (for joiner, mover, or leaver identity tasks) to automate onboarding/offboarding governance and verify activity in **Audit Logs**, **Sign-in Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Enforcing explicit user policy acknowledgment and automating identity lifecycle tasks under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) with full auditability.

---

## Business Requirement

Organizations need users to accept compliance or acceptable-use **Terms of Use** before accessing sensitive applications, and need automated **Lifecycle Workflows** so account provisioning, pre-hire/onboarding steps, or offboarding/access-removal tasks execute consistently instead of relying on manual checklists. Customers need **Microsoft Entra Terms of Use** and **Lifecycle Workflows** to standardize compliance acknowledgment and identity lifecycle automation with telemetry in **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Ensures auditable **Terms of Use** acceptance before granting access, reduces manual joiner/mover/leaver errors, and streams lifecycle and policy events to **Audit Logs** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity governance, policy, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID Governance** (or required P1/P2/Governance licensing for **Terms of Use** and **Lifecycle Workflows**), plus a test user account and target application/group.
- [x] **Administrator Access** — **Conditional Access Administrator**, **Identity Governance Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

A test user signs in to a target application through **Microsoft Entra ID** where **Conditional Access** (staged via **Report-only** before **On**, with **break-glass** accounts excluded) requires **Terms of Use** acceptance before granting access. Simultaneously, **Lifecycle Workflows** evaluate scheduled or triggered identity events (joiner, mover, or leaver) to run configured tasks automatically, while all acceptance, workflow, and sign-in events stream to **Entra Audit & Sign-In Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Test User"]) --> TOU{"📜 Terms of Use &<br/>Conditional Access Gate"}
    TOU -->|"Accepted / Report-Only"| App(["☁️ Target App / Resource"])
    TOU -->|"Declined / Unaccepted"| Block(["🚫 Access Blocked"])
    Lifecycle(["⚙️ Lifecycle Workflow<br/>Joiner / Mover / Leaver"]) --> Tasks(["🔄 Automated Identity Tasks"])
    TOU --> Logs(["📊 Audit & Sign-In Logs"])
    Tasks --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style TOU fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Lifecycle fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Tasks fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Create Terms of Use & Confirm Break-Glass Exclusions
1. Sign in to the **Microsoft Entra admin center** with required administrative privileges, and verify two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **Protection > Conditional Access > Terms of use > + New terms of use**, upload/enter a lab document (PDF/text), configure **Require users to expand the terms of use** and **Require users to consent on every device** (or standard recurrence/expiration settings), and create the policy.

### 2. Link Terms of Use via Conditional Access (Report-Only First) & Create Lifecycle Workflow
1. Create or update a **Conditional Access** policy targeting your test user/group (excluding **break-glass** accounts) and target app, set **Grant > Require terms of use** to your new policy, save in **Report-only** mode first to check evaluation, and then switch **Enable policy** to **On** for the test scope.
2. Navigate to **ID Governance > Lifecycle workflows > Workflows > + Create workflow**, choose a built-in template (such as **Onboard pre-hire** or **Offboard user**), scope to a dedicated test user/rule, review tasks, and create the workflow.

### 3. Test Terms of Use Acceptance & Workflow Execution
1. Sign in as the test user to the scoped application, review and **Accept** the **Terms of Use** prompt, and verify access succeeds.
2. Run or trigger the **Lifecycle workflow** on your test scope and inspect workflow run history and logs.

---

## Validation

How to verify success.

- [x] Confirm the **Terms of Use** policy appears in **Conditional Access > Terms of use**, is linked via **Conditional Access** (tested in **Report-only** mode first before **On** while **break-glass** accounts remain excluded), and records acceptance when the test user consents.
- [x] Verify the **Lifecycle workflow** runs on the intended test scope and completes or logs task execution status accurately.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (for Terms of Use acceptance and Lifecycle workflow events) and **Sign-in logs** (plus **Microsoft Sentinel** if connected).

> [!TIP]
> **Verification Tip:** Check the **Terms of use** policy's **Users** / acceptance status and **Audit logs** right after the test user accepts the terms to confirm consent tracking is active.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> User is not prompted for Terms of Use during sign-in</summary>
<br>

- Verify the **Conditional Access** policy referencing the **Terms of use** is **On** (not **Report-only** or **Off**), the user is in scope and not excluded, and any prior required acceptance has not already been satisfied.

</details>

<details>
<summary><strong>Issue 2:</strong> Lifecycle workflow fails or skips the test user</summary>
<br>

- Confirm **Microsoft Entra ID Governance** licensing is active, verify the workflow's scope/rule matches the test user, and inspect the workflow's run history for task-level error details.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or lifecycle testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Lifecycle & Lockout Safeguard:** Test **Lifecycle workflows** (especially offboarding/disable/removal tasks) on a dedicated non-production test account first, keep cloud-only **break-glass** accounts excluded from restrictive policies, and stage **Conditional Access** changes in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Terms of use** creation and **Conditional Access** grant control | `![Entra Terms of Use](./images/entra-terms-of-use.png)` |
| **Step 2** | **Lifecycle workflow** configuration and run history | `![Entra Lifecycle Workflow](./images/entra-lifecycle-workflow.png)` |
| **Validation** | **Entra Audit logs** and **Sign-in logs** confirming acceptance and workflow events | `![Entra Terms & Lifecycle Validation](./images/entra-tou-lifecycle-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Pairing **Terms of Use** with **Conditional Access** enforces explicit compliance acknowledgment before app access, while **Lifecycle Workflows** automate repeatable joiner/mover/leaver actions.
- **Key Takeaway 2:** Staging policies in **Report-only** mode, maintaining **break-glass** exclusions, and verifying **Audit / Sign-in / Sentinel** logs keeps governance safe and auditable.

---

## References

Microsoft Learn references.

- [Terms of use in Microsoft Entra Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/terms-of-use)
- [What are lifecycle workflows? - Microsoft Entra ID Governance](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows)
- [Create a lifecycle workflow in Microsoft Entra ID Governance](https://learn.microsoft.com/en-us/entra/id-governance/create-lifecycle-workflow)
