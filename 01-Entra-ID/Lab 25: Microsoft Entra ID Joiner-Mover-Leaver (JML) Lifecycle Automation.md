# Lab 25: Microsoft Entra ID Joiner-Mover-Leaver (JML) Lifecycle Automation

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-JML%20Lifecycle%20Workflows-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Joiner-Mover-Leaver (JML) Lifecycle Automation  
**Objective:** Demonstrate how to model end-to-end **Joiner-Mover-Leaver (JML)** identity transitions in **Microsoft Entra ID** using **Lifecycle Workflows**, attribute/group updates, **Entitlement Management** access packages, and **Conditional Access** (staged in **Report-only** mode first before **On**, with **break-glass** emergency access accounts excluded), and verify every stage in **Entra Audit Logs**, **Sign-in Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Automating **Joiner** (onboarding/pre-hire), **Mover** (role/department/attribute shift and access recertification), and **Leaver** (offboarding, session revocation, and access removal) workflows under **Zero Trust** (*Use Least Privilege* and *Assume Breach*).

---

## Business Requirement

Manual **Joiner-Mover-Leaver (JML)** processes create security gaps and operational delays: new joiners wait on accounts, movers retain old department or project permissions, and leavers sometimes keep active sessions or lingering access after departure. Customers need automated **JML** lifecycle controls in **Microsoft Entra ID Governance** so onboarding, role changes, and offboarding execute predictably, keep **Least Privilege** intact, and stream full audit trails to **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Eliminates orphaned accounts and "access creep" during **Mover** and **Leaver** events, speeds up **Joiner** readiness, and provides auditable lifecycle execution across **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for JML lifecycle, identity governance, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID Governance** (or required P2/Governance licensing for **Lifecycle Workflows** and **Entitlement Management**) and **Microsoft Entra ID P1/P2** for **Conditional Access**, plus dedicated non-production **Joiner**, **Mover**, and **Leaver** test accounts.
- [x] **Administrator Access** — **Identity Governance Administrator**, **Lifecycle Workflows Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

Identity attributes and lifecycle triggers drive **Microsoft Entra Lifecycle Workflows** across **Joiner**, **Mover**, and **Leaver** stages. Onboarding tasks prepare accounts/entitlements, **Mover** transitions update attributes/groups/access packages, and **Leaver** workflows disable access/revoke sessions/clean up assignments—evaluated alongside **Conditional Access** (staged via **Report-only** before **On**, with **break-glass** accounts excluded) and streamed to **Entra Audit & Sign-In Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    JML(["🔄 Identity Lifecycle Event<br/>Joiner • Mover • Leaver"]) --> LW["⚙️ Entra Lifecycle Workflows<br/>Automated Tasks & Rules"]
    LW -->|"Joiner"| Onboard(["✅ Provision & Onboard"])
    LW -->|"Mover"| Shift(["🔀 Update Scope & Access"])
    LW -->|"Leaver"| Offboard(["🛑 Disable, Revoke & Remove"])
    Shift --> CA{"🛡️ Conditional Access<br/>& Break-Glass Exclusions"}
    Offboard --> CA
    LW --> Logs(["📊 Entra Audit & Sign-In Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style JML fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style LW fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Onboard fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Shift fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Offboard fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style CA fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Confirm Break-Glass Exclusions & Prepare JML Test Identities
1. Sign in to the **Microsoft Entra admin center** with required administrative privileges, and verify two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Prepare dedicated non-production test accounts for **Joiner**, **Mover**, and **Leaver** scenarios so no production or administrative accounts are disrupted during workflow runs.

### 2. Configure Joiner, Mover & Leaver Lifecycle Workflows
1. Navigate to **ID Governance > Lifecycle workflows > Workflows > + Create workflow**.
2. Create or configure workflows for **Joiner** (for example, pre-hire/onboarding tasks such as generating a temporary pass or assigning initial group/package access), **Mover** (updating department/group scope or access package assignment for a role transition), and **Leaver** (offboarding tasks such as disabling sign-in / revoking sessions / removing assignments).
3. Scope each workflow strictly to the intended test user/attribute condition and stage any related **Conditional Access** policy in **Report-only** mode first before switching **Enable policy** to **On**.

### 3. Execute JML Scenarios & Review Logs
1. Trigger or run each workflow (**Joiner**, **Mover**, and **Leaver**) against its test account and inspect the workflow's **Runs** / task execution status.
2. Review **Microsoft Entra ID > Monitoring & health > Audit logs** and **Sign-in logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm **Joiner**, **Mover**, and **Leaver** workflows execute against their scoped test accounts without affecting **break-glass** emergency access accounts or unintended users.
- [x] Verify **Conditional Access** evaluation (staged in **Report-only** mode first before **On**) and user sign-in/access states match the expected **Joiner**, **Mover**, or **Leaver** outcome.
- [x] Inspect **Lifecycle workflow run history**, **Entra Audit logs**, and **Sign-in logs** (plus **Microsoft Sentinel** if connected) to confirm task completion and audit events.

> [!TIP]
> **Verification Tip:** Open the **Runs** tab inside each **Lifecycle workflow** to inspect individual task results (`Succeeded`, `Failed`, or `Skipped`) before checking **Audit logs** for directory-level changes.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Lifecycle workflow does not trigger or shows zero matching users</summary>
<br>

- Verify **Microsoft Entra ID Governance** licensing is active, confirm the workflow is enabled, and check that the test user's attributes/dates/group membership match the workflow scope rule.

</details>

<details>
<summary><strong>Issue 2:</strong> A specific JML task fails during workflow execution</summary>
<br>

- Open the failed run in **Workflows > [Workflow] > Runs** to view the exact task error message, and confirm required permissions/licenses exist for that task.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during JML or policy testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Offboarding & Lockout Safeguard:** Always test **Leaver** and offboarding workflows on dedicated non-production test users first, keep cloud-only **break-glass** emergency access accounts excluded from restrictive policies, and stage **Conditional Access** changes in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Lifecycle workflows** definitions for **Joiner**, **Mover**, and **Leaver** | `![Entra JML Workflows](./images/entra-jml-workflows.png)` |
| **Step 2** | Workflow **Runs** and task execution status for test accounts | `![Entra JML Workflow Runs](./images/entra-jml-workflow-runs.png)` |
| **Validation** | **Entra Audit logs** and **Sign-in logs** confirming **JML** lifecycle events | `![Entra JML Validation Logs](./images/entra-jml-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Automating **Joiner-Mover-Leaver (JML)** transitions through **Entra Lifecycle Workflows** reduces manual delay on onboarding, prevents permission drift on role moves, and enforces timely offboarding.
- **Key Takeaway 2:** Combining **JML** automation with **break-glass** exclusions, **Report-only** **Conditional Access** staging, and **Audit / Sign-in / Sentinel** logs keeps identity lifecycle governance reliable and auditable.

---

## References

Microsoft Learn references.

- [What are lifecycle workflows? - Microsoft Entra ID Governance](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows)
- [Create a lifecycle workflow in Microsoft Entra ID Governance](https://learn.microsoft.com/en-us/entra/id-governance/create-lifecycle-workflow)
- [Microsoft Entra ID Governance overview](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview)
