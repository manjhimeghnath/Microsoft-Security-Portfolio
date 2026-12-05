# Zero Trust Authentication Flow

[![Zero Trust](https://img.shields.io/badge/Architecture-Zero%20Trust-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Identity-Microsoft%20Entra%20ID-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Microsoft Sentinel](https://img.shields.io/badge/SIEM-Microsoft%20Sentinel-00A4EF?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/azure/sentinel/)

---

## Authentication & Access Flow Diagram

```mermaid
flowchart LR
    User(["👤 User"]) --> EntraID["🔐 Entra ID"]
    EntraID --> MFA["📱 MFA"]
    MFA --> ConditionalAccess{"🛡️ Conditional Access"}
    ConditionalAccess --> Application["☁️ Application"]
    Application --> Logs["📄 Logs"]
    Logs --> Sentinel(["🚨 Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraID fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style MFA fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style ConditionalAccess fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Application fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Stage-by-Stage Breakdown

| Stage | Component | Role in Zero Trust Flow |
| :--- | :--- | :--- |
| **1** | `User` | Initiates a sign-in or access request from a client or device. |
| **2** | `EntraID` | Receives the request and validates primary user identity and credentials. |
| **3** | `MFA` | Prompts for a second verification factor to strengthen authentication assurance. |
| **4** | `ConditionalAccess` | Evaluates signals (user risk, device state, location, app) and enforces access policy. |
| **5** | `Application` | Grants or blocks session access to the target workload or resource. |
| **6** | `Logs` | Captures sign-in, policy evaluation, and application access telemetry. |
| **7** | `Sentinel` | Aggregates and analyzes security logs for threat detection, correlation, and response. |

> [!NOTE]
> Every access step generates audit and sign-in signals that feed continuous monitoring and incident response in **Microsoft Sentinel**.
