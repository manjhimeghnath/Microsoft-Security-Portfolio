# Lab 2: Microsoft Entra ID Dynamic Groups & Administrative Units

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Use%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Dynamic%20Groups%20%26%20AUs-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Dynamic Groups & Administrative Units  
**Objective:** Demonstrate how to automate group membership in **Microsoft Entra ID** using **Dynamic Membership Rules** (based on user or device attributes) and restrict administrative delegation to defined organizational boundaries using **Administrative Units (AUs)** so delegated administrators only manage scoped identities and groups.

> [!NOTE]
> **Lab Focus:** Combining attribute-driven **Dynamic Groups** with scoped **Administrative Units** to enforce **Use Least Privilege** and eliminate manual group maintenance or tenant-wide admin over-permissioning.

---

## Business Requirement

In multi-department or regional enterprises, manually adding and removing users from groups as departments, job titles, or locations change leads to stale access and administrative overhead. At the same time, granting regional or departmental IT staff tenant-wide **User Administrator** or **Groups Administrator** roles violates **Least Privilege** by letting them modify executive accounts or other business units. Customers need **Dynamic Groups** to keep group memberships accurate automatically and **Administrative Units** to contain delegated administrative blast radius.

> [!IMPORTANT]
> **Customer Value:** Automates access lifecycle updates from directory attributes, restricts delegated admin permissions to specific departments or regions, and generates clear audit telemetry in **Microsoft Entra Audit Logs** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity and governance lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P1** (or P2) licensing enabled (required for Dynamic Groups and Administrative Units), plus test user accounts populated with attributes such as `department`, `country`, or `jobTitle`.
- [x] **Administrator Access** — **Global Administrator**, **Groups Administrator**, or **Privileged Role Administrator** permissions, plus a dedicated delegated administrator test account and excluded **break-glass** emergency access accounts.

---

## Architecture

User attributes (such as `department` or `country`) are evaluated continuously by the **Microsoft Entra ID Dynamic Group Rule Engine** to add or remove members automatically. Simultaneously, an **Administrative Unit (AU)** scopes those target users and groups so a **Delegated Admin** (assigned a scoped role such as **User Administrator** at the AU level) can manage in-scope identities without having tenant-wide administrative privileges. All membership updates and scoped admin actions are recorded in **Entra Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Users(["👤 Test Users<br/>(Department / Country Attributes)"]) --> DynRule{"⚙️ Dynamic Group<br/>Membership Rule Engine"}
    DynRule -->|"Attribute Matches"| DynGroup["👥 Dynamic Security Group"]
    Users --> AU{"🏛️ Administrative Unit<br/>(Scoped Boundary)"}
    DynGroup --> AU
    DelegatedAdmin(["🔑 Delegated Admin<br/>(AU-Scoped User Admin)"]) -->|"Permitted Within AU"| AU
    DelegatedAdmin -.->|"Denied Out-of-Scope"| TenantUsers(["🚫 Other Tenant Users / Admins"])
    DynRule --> Logs(["📊 Entra Audit Logs & Sentinel"])
    AU --> Logs

    style Users fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style DynRule fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style DynGroup fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style AU fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style DelegatedAdmin fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style TenantUsers fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
```

---

## Implementation Steps

### 1. Prepare User Attributes & Create a Dynamic Security Group
1. Sign in to the **Microsoft Entra admin center** as a **Groups Administrator** or **Global Administrator**.
2. Confirm two test users have target attributes populated under **Users > All users > [User] > Properties** (for example, set **Department** to `Cybersecurity` on User A and `Finance` on User B).
3. Navigate to **Groups > All groups > + New group** and configure:
   - **Group type:** `Security`
   - **Group name:** `SG-Dyn-Dept-Cybersecurity`
   - **Membership type:** `Dynamic User`
4. Click **Add dynamic query**, configure the rule (for example, `(user.department -eq "Cybersecurity")`), use **Validate Rules** to test User A vs. User B, and save/create the group.

### 2. Create an Administrative Unit & Add Scoped Members
1. Navigate to **Identity > Roles & admins > Administrative units** (or **Users > Administrative units**) and click **+ Add**.
2. Name the administrative unit (for example, `AU-Cybersecurity-Operations`), add a description, and create it.
3. Open `AU-Cybersecurity-Operations` and add the in-scope test user (`User A`) and/or `SG-Dyn-Dept-Cybersecurity` under **Users** and **Groups** (or configure dynamic membership rules on the AU if supported in your lab scenario).

### 3. Delegate an AU-Scoped Role & Test Access Boundaries
1. Inside `AU-Cybersecurity-Operations`, open **Roles and administrators**.
2. Select **User Administrator**, click **+ Add assignments**, and assign your dedicated **Delegated Admin** test user (not a Global Admin).
3. Sign in as the **Delegated Admin** test user and verify:
   - Password reset or profile updates succeed for `User A` (inside `AU-Cybersecurity-Operations`).
   - Password reset or profile updates are **blocked/disabled** for `User B` (outside `AU-Cybersecurity-Operations`).

---

## Validation

How to verify success.

- [x] Confirm `User A` (`Department = Cybersecurity`) appears automatically in `SG-Dyn-Dept-Cybersecurity` after dynamic rule processing, while `User B` does not.
- [x] Modify `User B`'s **Department** attribute to `Cybersecurity` (or remove it from `User A`) and confirm dynamic membership updates automatically.
- [x] Verify the **Delegated Admin** can manage users inside `AU-Cybersecurity-Operations` but cannot modify users outside the Administrative Unit.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (`Add member to group`, `Add member to administrative unit`, `Add scoped member to role`) to verify complete audit trails.

> [!TIP]
> **Verification Tip:** Use the **Validate Rules (Preview)** tab inside the dynamic group's **Dynamic membership rules** blade to test rule syntax immediately before waiting for background evaluation.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Dynamic group membership takes too long to populate or stays empty</summary>
<br>

- Check the **Dynamic membership rules > Overview / Processing status** in the group blade; background evaluation can take several minutes after creation or attribute changes.
- Verify attribute spelling, case/operator logic (for example, `-eq` vs. `-contains`), and ensure null-safe expressions where needed.

</details>

<details>
<summary><strong>Issue 2:</strong> Delegated Admin can still edit users outside the Administrative Unit</summary>
<br>

- Confirm the **Delegated Admin** was not accidentally assigned **User Administrator** at the **Tenant** root level under **Roles and administrators**.
- Verify the role assignment appears only inside `AU-Cybersecurity-Operations > Roles and administrators`.

</details>

<details>
<summary><strong>Issue 3:</strong> Dynamic Membership or Administrative Unit options are greyed out</summary>
<br>

- Verify **Microsoft Entra ID P1** (or P2) licenses are active on the tenant and that your account has **Groups Administrator**, **Privileged Role Administrator**, or **Global Administrator** permissions.

</details>

> [!WARNING]
> **Avoid Over-Broad Rules:** Always test dynamic membership queries with **Validate Rules** first—an overly broad rule (such as `-ne null`) can unintentionally pull external guests or service accounts into sensitive groups.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Dynamic group rule builder and **Validate Rules** preview | `![Dynamic Group Rule Validation](./images/entra-dynamic-group-rule.png)` |
| **Step 2** | Administrative Unit members and AU-scoped **User Administrator** assignment | `![Administrative Unit Scoped Role](./images/entra-au-scoped-role.png)` |
| **Validation** | Delegated admin test result and Entra Audit Logs showing membership/AU events | `![Dynamic Group & AU Validation](./images/entra-dyn-au-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** **Dynamic Groups** eliminate manual group drift by tying access directly to authoritative user or device attributes, while **Validate Rules** prevents syntax errors before deployment.
- **Key Takeaway 2:** **Administrative Units** enforce true **Least Privilege** for delegated IT support by bounding administrative roles to specific users, groups, or devices rather than the entire Entra tenant.

---

## References

Microsoft Learn references.

- [Manage rules for dynamic membership groups in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)
- [Validate a dynamic membership rule in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-rule-validation)
- [Administrative units in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)
