## Privileged Identity Management (PIM) Just-In-Time Activation

[![Microsoft Entra PIM](https://img.shields.io/badge/Microsoft%20Entra-Privileged%20Identity%20Management-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
[![Just-In-Time Access](https://img.shields.io/badge/Zero%20Trust-Just--In--Time%20%26%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)

**Microsoft Entra Privileged Identity Management (PIM)** enforces **Just-In-Time (JIT)** access by keeping high-privilege roles *eligible* rather than permanently active. When an administrator needs elevated permissions, PIM can require **MFA**, a **business justification**, a **ticket reference**, and **role approver sign-off** for a limited time window before issuing active access.

> [!IMPORTANT]
> **Eliminating Standing Privilege:** Keeping privileged roles inactive by default shrinks the window of opportunity if an account is compromised, while ensuring every elevation is time-bound, approved, and audited.

---

### PIM Just-In-Time Activation & Approval Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 👤 Eligible Admin
    participant Portal as 🖥️ Entra ID / PIM Portal
    participant CA as 🛡️ Conditional Access & MFA
    participant Approver as ✅ Role Approver
    participant EntraRBAC as 🔑 Entra ID / RBAC
    participant Logs as 📊 Audit Logs & Sentinel

    Admin->>Portal: Request JIT activation for eligible role (duration + justification)
    Portal->>CA: Evaluate risk, device & require MFA / auth strength
    alt MFA or Policy Check Fails
        CA-->>Admin: ❌ Deny activation
        CA->>Logs: Record failed activation attempt
    else MFA & Policy Check Pass
        CA-->>Portal: ✅ MFA verified
        alt Approval Required for Role
            Portal->>Approver: Send activation approval request
            Approver-->>Portal: Approve or Reject request
            alt Rejected or Timed Out
                Portal-->>Admin: ❌ Activation rejected / expired
                Portal->>Logs: Log rejected elevation request
            end
        end
        Portal->>EntraRBAC: Grant time-bound active role assignment (JIT)
        EntraRBAC-->>Admin: ✅ Elevated access active for set duration
        EntraRBAC->>Logs: Write PIM activation audit & role events
        Logs->>Sentinel: Stream telemetry for monitoring & alerts
        Note over Admin,EntraRBAC: Role auto-expires when duration ends
        EntraRBAC->>Logs: Log automatic role expiration
    end
```

---

### Key PIM Activation Controls & Governance Rules

| Control Stage | What Happens | Security & Compliance Benefit |
| :--- | :--- | :--- |
| **Eligible vs. Active Assignment** | Users hold *eligible* standing rather than continuous *active* privileges. | Removes always-on admin rights across tenants, groups, and resources. |
| **Authentication & Justification** | Prompts for **MFA** (or phishing-resistant authentication strength), reason/justification, and optional incident/change ticket ID. | Verifies identity strength and ties every elevation to an operational reason. |
| **Approver Workflow** | Routes high-impact role requests to designated **Role Approvers** with a configurable approval SLA. | Adds dual-control oversight for tier-0 and sensitive administrative roles. |
| **Time-Bound Expiration & Audit** | Automatically revokes active privileges after the configured hours/minutes and records activation/expiration events. | Enforces *Use Least Privilege* and provides a clean audit trail in **Entra Audit Logs** and **Microsoft Sentinel**. |

> [!TIP]
> **Best Practice:** Pair **PIM** with **Conditional Access** (requiring phishing-resistant MFA and compliant/managed devices) and **Entra ID Access Reviews** to periodically verify who remains eligible for sensitive roles.
