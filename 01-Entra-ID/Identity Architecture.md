# Identity Architecture

[![Identity & Access Management](https://img.shields.io/badge/IAM-Identity%20Architecture-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Microsoft Entra ID](https://img.shields.io/badge/Platform-Microsoft%20Entra%20ID-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)

---

## Identity Flow Diagram

```mermaid
flowchart LR
    User(["👤 User"]) --> Group["👥 Group"]
    Group --> Role["🔑 Role"]
    Role --> Application["☁️ Application"]
    Application --> AuditLogs(["📊 AuditLogs"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Group fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Role fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Application fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style AuditLogs fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
```

---

## Layer-by-Layer Summary

| Layer | Node | Role in Identity Architecture |
| :--- | :--- | :--- |
| **1** | `User` | Represents the authenticated human or service identity requesting access. |
| **2** | `Group` | Aggregates identities to simplify policy, access, and membership management. |
| **3** | `Role` | Defines scoped permissions and privileges granted to the group or identity. |
| **4** | `Application` | Enforces access and exposes resources or actions allowed by the assigned role. |
| **5** | `AuditLogs` | Records identity, role assignment, and application access events for monitoring and compliance. |

> [!TIP]
> **Governance Best Practice:** Assign roles to **Groups** (such as role-assignable groups or Privileged Identity Management) rather than directly to individual users to keep permissions auditable and scalable.
