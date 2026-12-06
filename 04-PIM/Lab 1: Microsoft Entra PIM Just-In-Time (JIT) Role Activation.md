# Lab: Microsoft Entra PIM Just-In-Time (JIT) Role Activation

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Least%20Privilege%20%26%20JIT-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra PIM](https://img.shields.io/badge/Microsoft%20Entra%20ID-PIM%20JIT%20Activation-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
[![Status](https://img.shields.io/badge/Lab%20Status-Completed%20%26%20Validated-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-roles)

---

## Objective

Demonstrate how to configure and validate **Just-In-Time (JIT)** privileged role activation in **Microsoft Entra Privileged Identity Management (PIM)** so administrative permissions remain *eligible* rather than permanently *active*, requiring **MFA**, a **justification**, **approval**, and a **time-bound expiration window** before granting access.

> [!NOTE]
> **Lab Focus:** Converting standing administrative privileges into time-bound, auditable, and approver-gated elevations using **Microsoft Entra PIM** alongside **Conditional Access** and **Audit Logs**.

---

## Business Requirement

Organizations with cloud and hybrid workloads face high risk when administrators hold permanent, always-on privileged roles—if a credential or session is compromised, attackers gain immediate high-level control. Customers need **JIT role activation** to enforce *Use Least Privilege* and *Assume Breach*, reduce standing attack surface, require explicit justification/approval for sensitive changes, and maintain a complete audit trail for compliance and security operations.

> [!IMPORTANT]
> **Customer Value:** Eliminates standing administrative privileges, enforces dual-control approval on sensitive roles, and generates high-signal activation/expiration telemetry for **Microsoft Entra Audit Logs** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity and governance testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P2** (or Governance) licensing enabled for PIM role management.
- [x] **Administrator Access** — **Privileged Role Administrator** or **Global Administrator** permissions to configure role settings, eligibility assignments, and approvers, plus a dedicated test administrator account and designated approver account.

---

## Architecture

Administrators are assigned roles as **Eligible** rather than **Active** in **Microsoft Entra PIM**. When elevation is needed, the user initiates a JIT activation request in **Entra ID / PIM**, which enforces **Conditional Access / MFA**, routes to a **Role Approver** if configured, and grants a temporary **Active** assignment that automatically expires and logs all events to **Entra Audit Logs** and **Microsoft Sentinel**.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 👤 Eligible Admin
    participant Portal as 🖥️ Entra ID / PIM Portal
    participant CA as 🛡️ Conditional Access & MFA
    participant Approver as ✅ Role Approver
    participant EntraRBAC as 🔑 Entra ID / PIM Role Engine
    participant Logs as 📊 Audit Logs & Sentinel

    Admin->>Portal: Request JIT activation (duration, justification & ticket ID)
    Portal->>CA: Evaluate policy signals & require MFA
    alt MFA or Policy Fails
        CA-->>Admin: ❌ Deny activation
        CA->>Logs: Record failed elevation attempt
    else MFA & Policy Pass
        CA-->>Portal: ✅ MFA verified
        Portal->>Approver: Request activation approval
        Approver-->>Portal: Approve request
        Portal->>EntraRBAC: Activate time-bound role assignment
        EntraRBAC-->>Admin: ✅ Active privileged access granted
        EntraRBAC->>Logs: Log PIM activation & expiration events
        Logs->>Sentinel: Stream audit & sign-in telemetry
    end
```

---

## Implementation Steps

### 1. Configure PIM Role Settings & Approval Rules
1. Sign in to the **Microsoft Entra admin center** as a **Privileged Role Administrator** or **Global Administrator**.
2. Navigate to **Identity Governance > Privileged Identity Management > Microsoft Entra roles > Roles**.
3. Select a target role (for example, **Conditional Access Administrator** or **User Administrator**) and open **Role settings**.
4. Configure **Activation** parameters:
   - Set **Activation maximum duration** (for example, `2` to `4` hours).
   - Require **Azure MFA** (or authentication strength) on activation.
   - Require **Justification** and **Ticketing information** on activation.
   - Assign one or more **Approvers** and enable **Require approval to activate**.

### 2. Assign an Eligible Role & Designated Approver
1. In the selected role's **Assignments** blade, click **Add assignments**.
2. Select the target test user and set **Assignment type** to **Eligible**.
3. Configure **Assignment duration** (for example, start date/time and a finite eligibility window) and save.
4. Confirm the designated **Approver** is assigned and has access to review pending PIM activation requests.

### 3. Perform JIT Role Activation & Approval
1. Sign in as the **Eligible Admin** test user and open **Microsoft Entra ID > Privileged Identity Management > My roles > Microsoft Entra roles**.
2. Click **Activate** next to the eligible role, enter the **Reason/Justification** and ticket details, and submit.
3. Complete the **MFA** challenge when prompted.
4. Sign in as the **Approver**, open **Approve requests**, review the justification, and **Approve** the activation request.

---

## Validation

How to verify success.

- [x] Confirm the eligible user's role transitions from **Eligible** to **Active** in **My roles** after approval and shows a countdown/expiration timestamp.
- [x] Verify the user can perform an action permitted by the activated role (and cannot perform it prior to activation or after expiration).
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (filtered by `PIM` / `RoleManagement`) to confirm request, approval, activation, and expiration records appear accurately.
- [x] Confirm emergency access (**break-glass**) accounts remain excluded from restrictive sign-in blocks and are monitored separately.

> [!TIP]
> **Verification Tip:** Check both **Active assignments** and **Audit logs** right after activation and again after the role expires to confirm automatic revocation works as expected.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> "Activate" option is missing or role shows as already permanently Active</summary>
<br>

- Verify the user has an **Eligible** assignment rather than a legacy permanent **Active** assignment in **Roles > Assignments**.
- Check **Microsoft Entra ID P2** licensing availability on the tenant and assigned user.

</details>

<details>
<summary><strong>Issue 2:</strong> Activation request stays stuck in "Pending admin approval"</summary>
<br>

- Confirm **Require approval to activate** is enabled in the role's **Role settings** and at least one valid **Approver** is assigned.
- Have the approver check **Privileged Identity Management > Approve requests** and verify their account is active and not blocked by Conditional Access.

</details>

<details>
<summary><strong>Issue 3:</strong> MFA or Conditional Access blocks activation</summary>
<br>

- Ensure the test user has registered an approved MFA method and meets Conditional Access device/location requirements.
- Review **Sign-in logs** for the exact Conditional Access failure reason.

</details>

> [!WARNING]
> **Avoid Lockouts:** Always maintain dedicated emergency access (**break-glass**) accounts and test role settings on a non-production test user before applying strict approval rules to all administrators.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | PIM role settings showing max duration, MFA, and approver requirement | `![PIM Role Settings](./images/pim-role-settings.png)` |
| **Step 2** | Eligible role assignment and activation request form | `![PIM Activation Request](./images/pim-activation-request.png)` |
| **Validation** | Active role status and Entra Audit Logs showing activation/approval | `![PIM Validation Logs](./images/pim-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Keeping privileged roles **eligible** with short activation windows and required approval significantly reduces blast radius compared to standing privileges.
- **Key Takeaway 2:** Pairing **PIM** with **Conditional Access** and **Audit Logs** ensures elevations are both context-verified and traceable during security reviews or incident investigations.

---

## References

Microsoft Learn references.

- [Configure Microsoft Entra roles settings in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-role-settings)
- [Activate my Microsoft Entra roles in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-roles)
- [Microsoft Entra Privileged Identity Management Overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
