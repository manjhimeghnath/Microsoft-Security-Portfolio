# Lab 1: Microsoft Entra ID Core Identity, Groups & Role Governance

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Identity%20Pillar-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-IAM%20%26%20Governance-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Lab Status](https://img.shields.io/badge/Lab%20Status-Ready%20for%20Execution-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Core Identity, Groups & Role Governance  
**Objective:** Demonstrate how to provision and manage identities, security/role-assignable groups, scoped **RBAC** roles, and **break-glass** safeguards in **Microsoft Entra ID**, and verify identity and administrative activity across **Sign-in logs**, **Audit logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Building a clean, auditable **Microsoft Entra ID** identity foundation aligned with **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*).

---

## Business Requirement

Organizations scaling cloud and hybrid environments face sprawl when users, groups, and administrative roles are created inconsistently or assigned broad standing access. Customers need structured **Microsoft Entra ID** identity and role management to enforce least privilege, maintain safe emergency access (**break-glass**) accounts, test access changes in **Report-only** mode, and keep full auditability for security and compliance teams.

> [!IMPORTANT]
> **Customer Value:** Establishes a repeatable identity and access baseline, limits privilege blast radius, and provides clear audit and sign-in telemetry in **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment for identity and security lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with test identities, groups, roles, and required licensing (such as Entra ID P1/P2 for Conditional Access, PIM, or governance features used in testing).
- [x] **Administrator Access** — Appropriate **Global Administrator**, **User Administrator**, **Groups Administrator**, or **Privileged Role Administrator** permissions, plus at least two excluded **break-glass** emergency access accounts.

---

## Architecture

Users and groups in **Microsoft Entra ID** are mapped to scoped **RBAC** roles (and **PIM** eligibility where used) to access applications and directory resources, governed by **Conditional Access** (staged via **Report-only** before enforcement with **break-glass** exclusions) and recorded in **Entra Audit & Sign-In Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 User / Identity"]) --> Group["👥 Entra Group<br/>(Assigned / Role-Assignable)"]
    Group --> Role{"🔑 Scoped RBAC / PIM Role"}
    Role --> CA{"🛡️ Conditional Access<br/>& Break-Glass Exclusions"}
    CA -->|"Permitted"| App(["☁️ Application / Directory"])
    CA -->|"Denied"| Block(["🚫 Access Blocked"])
    App --> Logs(["📊 Audit & Sign-In Logs"])
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Group fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Role fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Create Test Identities, Groups & Verify Break-Glass Accounts
1. Sign in to the **Microsoft Entra admin center** with required administrative privileges.
2. Create a dedicated **test user** and a **security group** (enable **Microsoft Entra roles can be assigned to the group** only if assigning directory roles to the group).
3. Verify at least two cloud-only **emergency access (break-glass)** accounts exist, are excluded from restrictive policies, and are monitored via alerts.

### 2. Assign Least-Privilege Role & Test Access Policy
1. Assign a least-privilege **Microsoft Entra role** (such as **User Administrator** or **Groups Administrator**, scoped via **Administrative Units** if applicable, or **Eligible** via **PIM**) to the test identity or role-assignable group.
2. Verify any related **Conditional Access** policy is tested in **Report-only** mode before switching to **On** for the test scope.

### 3. Perform Test Sign-In & Administrative Action
1. Sign in with the test user account and execute a permitted administrative or application action within the assigned role scope.
2. Attempt a restricted action outside the role or policy scope to verify access boundaries.

---

## Validation

How to verify success.

- [x] Confirm the test user and group appear as expected in **Microsoft Entra ID** and can perform actions allowed by the assigned role while being blocked from out-of-scope actions.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** and **Audit logs** to verify authentication, role assignment, and directory change records.
- [x] Confirm **break-glass** accounts remain excluded from restrictive blocks and telemetry flows to **Microsoft Sentinel** or your log workspace.

> [!TIP]
> **Verification Tip:** Filter **Audit logs** by target user, group, or role name right after making changes to confirm exact actor, timestamp, and status details.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Group cannot be selected for a Microsoft Entra role assignment</summary>
<br>

- Confirm the group was created with **Microsoft Entra roles can be assigned to the group** enabled at creation time (this setting cannot be toggled on an existing group afterward).

</details>

<details>
<summary><strong>Issue 2:</strong> Test user lacks expected permissions or gets blocked on sign-in</summary>
<br>

- Verify the role assignment scope (**Tenant-wide** vs. **Administrative Unit**) and whether **PIM** requires activation first.
- Check **Sign-in logs** and **Conditional Access** evaluation details for any block or MFA requirement.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or role testing</summary>
<br>

- Sign in using an excluded **break-glass** account and revert restrictive policies to **Report-only** or restore role assignments.

</details>

> [!WARNING]
> **Avoid Lockouts:** Always maintain excluded **break-glass** accounts and test role or **Conditional Access** changes on non-production test identities before broad rollout.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Test user, group, and break-glass exclusion configuration in Entra ID | `![Entra Users and Groups](./images/entra-users-groups.png)` |
| **Step 2** | Scoped role assignment and Conditional Access policy status | `![Entra Role Assignment](./images/entra-role-assignment.png)` |
| **Validation** | Entra Sign-in logs and Audit logs confirming test activity | `![Entra Logs Validation](./images/entra-logs-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Scoping roles to least privilege (using targeted roles, **Administrative Units**, or **PIM**) and grouping identities cleanly keeps permissions manageable and auditable.
- **Key Takeaway 2:** Pairing **Report-only** policy testing, **break-glass** exclusions, and **Audit / Sign-in log** checks prevents accidental lockouts while building strong identity governance.

---

## References

Microsoft Learn references.

- [What is Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra)
- [Microsoft Entra built-in roles](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference)
- [Emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
