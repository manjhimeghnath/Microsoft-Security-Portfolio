# Lab 17: Microsoft Entra ID Dynamic Membership Groups & Administrative Units

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Use%20Least%20Privilege%20%7C%20Scoped%20Delegation-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Dynamic%20Groups%20%26%20AUs-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Dynamic Membership Groups & Administrative Units  
**Objective:** Demonstrate how to create a **Dynamic Membership Group** (using a membership rule on user or device attributes) and an **Administrative Unit (AU)** in **Microsoft Entra ID**, delegate a scoped role (such as **Helpdesk Administrator** or **User Administrator**) strictly within the **Administrative Unit**, keep **break-glass** emergency access accounts excluded from restrictive policies, and verify membership evaluation, delegated scope boundaries, and audit events in **Entra Audit Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Automating group memberships dynamically while restricting administrative authority to an **Administrative Unit** boundary under **Zero Trust** (*Use Least Privilege* and *Verify Explicitly*).

---

## Business Requirement

Static group assignments drift as employees change departments, locations, or roles, while tenant-wide administrative roles grant far broader control than regional or business-unit support teams need. Customers need **Microsoft Entra Dynamic Membership Groups** to maintain attribute-driven memberships automatically and **Administrative Units** to scope administrative roles to specific users, groups, or devices without granting tenant-wide control.

> [!IMPORTANT]
> **Customer Value:** Reduces manual group maintenance and stale memberships, enforces fine-grained **Least Privilege** delegation via **Administrative Units**, and provides clear auditability across **Entra Audit Logs** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, delegation, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with **Microsoft Entra ID P1** (or P2) licensing for dynamic membership rules and administrative units, plus test user accounts with distinct attributes (for example, `department` or `usageLocation`).
- [x] **Administrator Access** — **Groups Administrator**, **Privileged Role Administrator**, or **Global Administrator** permissions, plus a delegated test administrator account and at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

User or device attributes in **Microsoft Entra ID** are evaluated by the membership rule engine to populate **Dynamic Membership Groups** automatically. **Administrative Units** group scoped directory objects and bind scoped role assignments (such as **Helpdesk Administrator** or **User Administrator**) so delegated admins can manage only in-scope objects while out-of-scope objects remain protected. Any related **Conditional Access** policies (staged in **Report-only** mode first before **On**, with **break-glass** accounts excluded) govern access, and all membership and role events stream to **Entra Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    AttrSrc(["📋 User / Device Attributes"]) --> DynRule["⚙️ Dynamic Membership Rule<br/>Auto-Evaluated Group"]
    DynRule --> AU["🏛️ Administrative Unit (AU)<br/>Scoped Members & Role"]
    AU -->|"In-Scope Admin Action"| Allowed(["✅ Scoped Action Permitted"])
    AU -->|"Out-of-Scope Admin Action"| Denied(["🚫 Access Denied / Out of Scope"])
    DynRule --> Logs(["📊 Entra Audit Logs"])
    AU --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style AttrSrc fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style DynRule fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style AU fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Allowed fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Denied fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Create a Dynamic Membership Group & Verify Break-Glass Exclusions
1. Sign in to the **Microsoft Entra admin center** as a **Groups Administrator** or **Global Administrator**, and verify two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **Groups > All groups > + New group**, select **Security** as the group type, choose **Dynamic User** (or **Dynamic Device**) for **Membership type**, and enter a clear group name.
3. Select **Add dynamic query**, build a rule targeting a test attribute (for example, `user.department -eq "LabSecurity"`), save the query, and create the group.

### 2. Create an Administrative Unit & Assign a Scoped Role
1. Navigate to **Identity governance > Administrative units** (or **Roles and admins > Administrative units**) and click **+ Add** to create an **Administrative Unit** (for example, `AU-Lab-Operations`).
2. Add your dynamic group or test user(s) as members of the **Administrative Unit**.
3. Under the **Administrative Unit > Roles and administrators**, select a scoped role (such as **Helpdesk Administrator** or **User Administrator**) and assign it to your delegated test admin user so the role is scoped to this **Administrative Unit** rather than the entire directory.

### 3. Test Dynamic Membership & AU Scope Boundary
1. Update a test user's attribute (`department`) to match the dynamic rule and verify they are added automatically (and removed when the attribute no longer matches).
2. Sign in as the **AU-scoped** test admin to verify they can manage an **in-scope** user inside the **Administrative Unit** and cannot manage an **out-of-scope** user outside the **Administrative Unit**.

---

## Validation

How to verify success.

- [x] Confirm the **Dynamic Membership Group** evaluates its rule and automatically adds/removes members when matching attributes change.
- [x] Verify the **Administrative Unit** contains the intended members and the scoped role grants access only within the **AU** boundary (blocking out-of-scope management actions), while **break-glass** accounts remain excluded and any related **Conditional Access** policy is staged in **Report-only** mode first before **On**.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (for dynamic group membership updates, AU creation/membership changes, and role assignments) and **Sign-in logs** (plus **Microsoft Sentinel** if connected).

> [!TIP]
> **Verification Tip:** Check **Groups > [Dynamic Group] > Dynamic membership rules > Processing status** to confirm rule evaluation completed without syntax or attribute errors.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Dynamic group members do not appear or rule fails syntax validation</summary>
<br>

- Verify **Microsoft Entra ID P1/P2** licensing is active, check rule syntax/property names (such as `user.department`), and confirm target users have the expected attribute values populated.

</details>

<details>
<summary><strong>Issue 2:</strong> Scoped admin can—or cannot—manage a target user unexpectedly</summary>
<br>

- Confirm the role was assigned **within the Administrative Unit** (not tenant-wide) and verify whether the target user is actually a member of that **Administrative Unit**.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or role testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert restrictive policies to **Report-only** or adjust role/scope assignments.

</details>

> [!WARNING]
> **Scope & Lockout Safeguard:** Double-check whether a role assignment is scoped to an **Administrative Unit** or directory-wide before saving, keep cloud-only **break-glass** accounts excluded from restrictive policies, and test **Conditional Access** changes in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Dynamic Membership Group** rule builder and evaluated group members | `![Entra Dynamic Group](./images/entra-dynamic-group-rule.png)` |
| **Step 2** | **Administrative Unit** members and scoped role assignment | `![Entra Administrative Unit](./images/entra-au-scoped-role.png)` |
| **Validation** | **Entra Audit logs** confirming dynamic membership and AU role events | `![Entra Dynamic AU Validation](./images/entra-dynamic-au-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** **Dynamic Membership Groups** keep group memberships aligned with directory attributes automatically, while **Administrative Units** enforce **Least Privilege** by scoping admin roles to specific boundaries.
- **Key Takeaway 2:** Validating both in-scope and out-of-scope admin actions alongside **Audit / Sign-in / Sentinel** logs, **Report-only** staging, and **break-glass** exclusions keeps delegated administration safe and auditable.

---

## References

Microsoft Learn references.

- [Create a dynamic membership group in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)
- [Administrative units in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)
- [Assign Microsoft Entra roles with administrative units](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-assign-roles)
