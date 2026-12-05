# Lab 4: Microsoft Entra ID Core Users, Groups & Device Management

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Users%2C%20Groups%20%26%20Devices-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Core Users, Groups & Device Management  
**Objective:** Demonstrate how to create and manage **Users**, **Security/Role-Assignable Groups**, and **Devices** in **Microsoft Entra ID**, apply scoped **RBAC** roles and **Conditional Access** device/policy checks (staged via **Report-only** mode with **break-glass** exclusions), and verify directory and authentication activity in **Audit Logs**, **Sign-in Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Completing the core **01-Entra-ID** operational baseline—user lifecycle, group scoping, and device identity visibility—to support **SC-300**, **SC-100**, and **Zero Trust** enforcement.

---

## Business Requirement

Organizations need consistent identity, group, and device records before layering advanced access controls, privilege elevation, or threat detection. Without clear user and group structure or visibility into **Microsoft Entra** registered/joined/compliant devices, administrators face orphaned accounts, over-privileged groups, and blind spots during sign-in or incident investigations.

> [!IMPORTANT]
> **Customer Value:** Establishes a clean identity and device foundation in **Microsoft Entra ID**, enforces **Least Privilege** through scoped groups and roles, and feeds trustworthy identity and device signals into **Conditional Access**, **Audit Logs**, and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, device, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with user/group/device management, test user and device identities, and **Microsoft Entra ID P1** (or P2) where Conditional Access device/policy rules are evaluated.
- [x] **Administrator Access** — **User Administrator**, **Groups Administrator**, **Cloud Device Administrator**, or **Global Administrator** permissions, plus at least two excluded **break-glass** emergency access accounts.

---

## Architecture

Administrators provision **Users**, organize **Groups** (standard security groups or role-assignable groups), and track **Devices** in **Microsoft Entra ID**. Scoped roles and **Conditional Access** policies (tested in **Report-only** mode before switching to **On**, with **break-glass** accounts excluded) govern access to applications and resources, while all directory, group, device, and sign-in events stream to **Entra Audit & Sign-In Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Admin(["🔑 Admin / Operator"]) --> EntraCore["🔐 Microsoft Entra ID<br/>Users, Groups & Devices"]
    EntraCore --> RoleGroup["👥 Scoped Roles & Groups<br/>Least Privilege"]
    RoleGroup --> CA{"🛡️ Conditional Access<br/>Device & Access Gate"}
    CA -->|"Permitted"| App(["☁️ Cloud App / Resource"])
    CA -->|"Denied"| Block(["🚫 Access Blocked"])
    EntraCore --> Logs(["📊 Audit & Sign-In Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style Admin fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraCore fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style RoleGroup fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Create a Test User & Security Group
1. Sign in to the **Microsoft Entra admin center** with required administrative permissions.
2. Navigate to **Users > All users > + New user > Create new user**, populate the user profile (name, UPN, usage location, and department/properties), and create the account.
3. Navigate to **Groups > All groups > + New group**, create a **Security** group (enable **Microsoft Entra roles can be assigned to the group** only if needed for role assignment), and add the test user as a member.

### 2. Inspect Device Objects & Verify Break-Glass Exclusions
1. Navigate to **Devices > All devices** to review registered, Microsoft Entra joined, or hybrid joined devices, their ownership/enabled state, and compliance/join attributes.
2. Confirm two cloud-only **break-glass** emergency access accounts are excluded from restrictive policies and monitored via sign-in alerts.

### 3. Validate Sign-In & Policy Evaluation
1. Sign in with the test user from a test device/browser, and verify any related **Conditional Access** policy is tested in **Report-only** mode before switching to **On** for the test scope.
2. Check user/group/device properties and sign-in behavior against your lab scope.

---

## Validation

How to verify success.

- [x] Confirm the new user and group appear in **Microsoft Entra ID** with accurate properties, group membership, and scoped permissions.
- [x] Verify device records in **Devices > All devices** show expected status/attributes and sign-in events reflect the user, group, and device context.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** and **Sign-in logs** (and **Microsoft Sentinel** if connected) to confirm directory and sign-in events are recorded accurately.

> [!TIP]
> **Verification Tip:** Check both **Audit logs** (for user/group/device changes) and **Sign-in logs** (for authentication and device/Conditional Access details) after running your test sign-in.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> New user cannot sign in or lacks expected group/app access</summary>
<br>

- Verify the account status is **Enabled**, a **Usage location** is set if required by licensing/apps, and the user is a member of the target group or assigned app.
- Check **Sign-in logs** for authentication or **Conditional Access** errors.

</details>

<details>
<summary><strong>Issue 2:</strong> Device does not appear or shows unexpected join/compliance state</summary>
<br>

- Confirm the device completed Microsoft Entra registration/join and has network connectivity to Entra endpoints.
- Allow time for device sync or policy evaluation and inspect **Devices > All devices** details.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or role testing</summary>
<br>

- Sign in using an excluded **break-glass** account and revert restrictive policies to **Report-only** or adjust role/group assignments.

</details>

> [!WARNING]
> **Avoid Lockouts:** Always maintain excluded **break-glass** accounts and test role or **Conditional Access** changes in **Report-only** mode before applying them broadly.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Newly created user and security group membership in Entra ID | `![Entra User and Group](./images/entra-user-group-setup.png)` |
| **Step 2** | Entra ID **All devices** view and break-glass exclusions | `![Entra Devices View](./images/entra-devices-view.png)` |
| **Validation** | Entra Audit logs and Sign-in logs confirming test activity | `![Entra Core Validation](./images/entra-core-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Keeping user attributes, group memberships, and device records accurate in **Microsoft Entra ID** makes downstream **Conditional Access**, role delegation, and **Sentinel** investigations far cleaner.
- **Key Takeaway 2:** Combining **Report-only** testing, **break-glass** exclusions, and log checks creates a reliable operational baseline before scaling to broader policies.

---

## References

Microsoft Learn references.

- [Add or delete users using Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-add-delete)
- [Manage Microsoft Entra groups and group membership](https://learn.microsoft.com/en-us/entra/identity/users/groups-manage-membership)
- [Manage devices in the Microsoft Entra admin center](https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities)
