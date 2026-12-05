## Microsoft Entra Conditional Access Policies & RBAC Roles

[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Conditional%20Access%20%26%20RBAC-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Least Privilege](https://img.shields.io/badge/Zero%20Trust-Least%20Privilege%20%26%20PIM-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)

In **Microsoft Entra ID**, **Conditional Access policies** and **Role-Based Access Control (RBAC)** work together to enforce Zero Trust: Conditional Access governs **how and under what conditions** a session is allowed (`Authentication` and `Session/Grant` enforcement), while RBAC defines **what administrative or directory actions** an identity can perform (`Authorization`).

> [!IMPORTANT]
> Combining **RBAC** with **Privileged Identity Management (PIM)** and **Conditional Access** eliminates standing privileges by requiring time-bound, just-in-time role activation backed by strong authentication and device/risk checks.

---

### How Conditional Access & RBAC Work Together

```mermaid
flowchart LR
    Identity(["👤 User / Admin / Agent"]) --> PIM{"⏳ PIM Activation<br/>JIT & Approval"}
    PIM --> CA{"🛡️ Conditional Access<br/>Signals, MFA, Device, Risk"}
    CA -->|"Denied / Non-Compliant"| Block(["🚫 Access Blocked"])
    CA -->|"Compliant"| RBAC{"🔑 Microsoft Entra RBAC<br/>Built-in / Custom Roles & Scope"}
    RBAC --> Scope(["🎯 Scoped Resources<br/>Tenant, App, or Admin Unit"])
    Scope --> Audit(["📊 Entra Logs & Sentinel"])

    style Identity fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style PIM fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style RBAC fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Scope fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Audit fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
```

---

### Key Microsoft Entra RBAC Roles & Governance Controls

| Role / Control | Scope & Purpose | Recommended Governance Practice |
| :--- | :--- | :--- |
| **Global Administrator** | Full access to manage Microsoft Entra ID and connected Microsoft services. | Keep assignments minimal; use **PIM** for just-in-time elevation and maintain separate **break-glass** accounts. |
| **Conditional Access Administrator** | Creates and manages Conditional Access policies, authentication strengths, named locations, and terms of use. | Enforce phishing-resistant MFA and test policy changes in **Report-only** mode before broad enforcement. |
| **Privileged Role Administrator** | Manages Microsoft Entra role assignments and **Privileged Identity Management (PIM)** settings/approvals. | Require approval workflows, activation justification, and periodic access reviews. |
| **Security Administrator / Security Reader** | Manages or reads security configurations, alerts, and policies across Entra ID and Microsoft security tools. | Pair least-privilege administrative roles with **Administrative Units** to scope permissions where possible. |
| **User / Groups / Authentication Administrators** | Manage users, groups, or non-admin authentication methods with narrower blast radius than Global Admin. | Scope to **Administrative Units** and **role-assignable groups** rather than granting tenant-wide standing access. |

> [!TIP]
> **Least-Privilege Tip:** Use **Administrative Units** to restrict a role's scope to a specific department, region, or subset of users/devices, and use **Custom Roles** when built-in roles grant broader permissions than needed.
