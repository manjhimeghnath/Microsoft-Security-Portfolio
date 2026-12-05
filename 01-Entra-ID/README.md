## 01 — Microsoft Entra ID

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Identity%20Pillar-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-IAM%20%26%20Governance-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Status](https://img.shields.io/badge/Status-In%20Progress-FFB900?style=for-the-badge&logo=githubactions&logoColor=black)](#01--microsoft-entra-id)
[![SC-300](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/)

> [!NOTE]
> **Objective:** Document my **Microsoft Entra ID** learning journey, hands-on labs, architecture designs, and implementation guides aligned with **SC-300** (Identity and Access Administrator) and **SC-100** (Cybersecurity Architect) certification objectives and **Zero Trust** principles (*Verify Explicitly*, *Use Least Privilege*, and *Assume Breach*).

---

### Identity & Access Architecture Overview

```mermaid
flowchart LR
    Identity(["👤 Users & Guests<br/>External Identities"]) --> Groups(["👥 Groups & Dynamic Groups<br/>Device & User Rules"])
    Groups --> AU{"🏛️ Administrative Units<br/>Scoped Delegation"}
    AU --> Access(["🔑 Scoped Roles & Apps<br/>Device & Policy Gate"])
    Access --> Logs(["📊 Sign-In & Audit Logs<br/>Sentinel Telemetry"])

    style Identity fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Groups fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style AU fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Access fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Logs fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
```

---

### Topics Covered, Planned Labs & Certification Alignment

| Domain | Topics Covered | Planned Labs | Alignment |
| :--- | :--- | :--- | :--- |
| **Identities & Guests** | • **User Management**<br>• **External Identities** | • **Create Users**<br>• **Invite Guest Users** | `SC-300` · `SC-100` |
| **Groups & Scope** | • **Group Management**<br>• **Dynamic Groups**<br>• **Administrative Units** | • **Create Groups**<br>• **Configure Dynamic Groups**<br>• **Configure Administrative Units** | `SC-300` · `SC-100` |
| **Endpoints & Governance** | • **Device Management**<br>• Least-privilege delegation & audit validation | • Lab validation via Entra Sign-In & Audit Logs | `SC-300` · `SC-100` |

> [!IMPORTANT]
> **Lab & Governance Standards:** Every lab follows a consistent structure with objectives, business requirements, prerequisites, Mermaid architecture diagrams, step-by-step implementation, validation checks, troubleshooting notes, and Microsoft Learn references—incorporating **break-glass** exclusions and **Report-only** testing wherever access policies apply.

---

### Certification & Current Progress

- **Certification Alignment:** **SC-300** (*Microsoft Certified: Identity and Access Administrator Associate*) and **SC-100** (*Microsoft Certified: Cybersecurity Architect Expert*)
- **Current Status:** 🚧 **In Progress** — Building out hands-on lab writeups, validation evidence, and architecture diagrams under `01-Entra-ID/`.
