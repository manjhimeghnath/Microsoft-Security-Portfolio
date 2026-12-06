# Lab 1: Enterprise Security Architecture & Zero Trust Control Mapping

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Security%20Architecture-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Identity%20%26%20Access-Microsoft%20Entra%20ID-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Security Operations](https://img.shields.io/badge/Operations-Sentinel%20%7C%20Defender%20%7C%20Purview-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/security/)

---

## Lab Name & Objective

**Lab Name:** Enterprise Security Architecture & Zero Trust Control Mapping  
**Objective:** Demonstrate how to design, document, and validate a layered **Security Architecture** aligned with **Zero Trust** principles across **Microsoft Entra ID** (authentication, **Conditional Access**, **RBAC**, and **PIM**), **Microsoft Defender** (threat protection and posture), **Microsoft Purview** (data protection), and **Microsoft Sentinel** (centralized telemetry and incident response).

> [!NOTE]
> **Lab Focus:** Translating **Zero Trust** (*Verify Explicitly*, *Use Least Privilege*, and *Assume Breach*) into a clear, end-to-end reference architecture with measurable controls and auditability.

---

## Business Requirement

Organizations often deploy point security tools in isolation, leaving gaps between identity enforcement, endpoint/cloud threat detection, data protection, and centralized security monitoring. Customers need a cohesive **Security Architecture** that maps security controls to business risk, prevents standing privilege and unverified access, maintains safe operational fallbacks (such as **break-glass** accounts and **Report-only** testing), and gives security teams unified visibility.

> [!IMPORTANT]
> **Customer Value:** Aligns security investments with business risk, reduces blast radius across identities, apps, data, and infrastructure, and standardizes how architectural controls are verified and audited.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment for architecture validation and logging/security services.
- [x] **Microsoft Entra ID** — Tenant configured with test identities, groups, roles, and required licensing (such as Entra ID P1/P2 for Conditional Access and PIM).
- [x] **Administrator Access** — Appropriate **Global Administrator**, **Security Administrator**, **Conditional Access Administrator**, or **Privileged Role Administrator** permissions, plus at least two excluded **break-glass** emergency access accounts.

---

## Architecture

The reference **Security Architecture** enforces **Verify Explicitly** at the identity and access boundary via **Microsoft Entra ID** and **Conditional Access** (with **Report-only** staging and **break-glass** exclusions), enforces **Use Least Privilege** via scoped **RBAC**, **PIM** just-in-time activation, and **Purview** data controls, and operationalizes **Assume Breach** by streaming identity, threat, and audit telemetry from **Microsoft Entra ID** and **Microsoft Defender** into **Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Identity(["👤 User / Admin / Workload"]) --> EntraCA{"🛡️ Identity & Access<br/>Entra ID, MFA & Conditional Access"}
    EntraCA -->|"Denied / High Risk"| Block(["🚫 Blocked Access"])
    EntraCA -->|"Verified"| PrivData{"🔑 Least Privilege & Data<br/>RBAC / PIM & Purview"}
    PrivData --> Workloads(["☁️ Apps, Endpoints & Cloud Data"])
    Workloads --> Defender["🦠 Threat & Posture<br/>Microsoft Defender"]
    EntraCA --> Telemetry(["📊 Centralized Telemetry<br/>Audit Logs & Microsoft Sentinel"])
    PrivData --> Telemetry
    Defender --> Telemetry

    style Identity fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraCA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style PrivData fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Workloads fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Defender fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Telemetry fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Define Security Zones, Trust Boundaries & Exclusions
1. Map the target environment's trust boundaries (identities, endpoints, cloud apps/workloads, data, and logging/SIEM).
2. Confirm two cloud-only **break-glass** emergency access accounts are documented, monitored via alerts, and excluded from restrictive access policies.
3. Establish naming conventions and test groups/accounts for controlled architectural validation.

### 2. Configure Identity, Access & Least-Privilege Controls
1. Configure **Conditional Access** and **MFA** policies on a test scope, starting in **Report-only** mode before switching to **On**.
2. Apply **Least Privilege** using scoped **RBAC** roles, **eligible** **PIM** assignments, and/or **Purview** data governance controls as applicable to your lab scope.

### 3. Connect Telemetry & Validate End-to-End Flow
1. Verify sign-in logs, audit logs, and security/threat events flow to **Entra Logs** and **Microsoft Sentinel** (or your target monitoring workspace).
2. Run a controlled test sign-in or access scenario across the architectural layers.

---

## Validation

How to verify success.

- [x] Confirm each architectural control layer (**Conditional Access / MFA**, **RBAC / PIM / Purview**, and **Defender / Sentinel** telemetry) behaves as designed during test execution.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** and **Audit logs** (plus **Microsoft Sentinel** if connected) to verify policy evaluation, access decisions, and event recording.
- [x] Confirm **break-glass** exclusions and **Report-only** staging work safely without unintended lockouts or broad disruption.

> [!TIP]
> **Verification Tip:** Trace a single test identity event from sign-in evaluation (**Conditional Access**), through permission/data enforcement (**RBAC / PIM / Purview**), to log/alert visibility (**Audit Logs / Sentinel**).

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Control gaps or unexpected allow/deny behavior across layers</summary>
<br>

- Check policy state (**Report-only** vs. **On**), group inclusions/exclusions, role scope, and assignment filters.
- Review **Sign-in logs** and **Audit logs** to pinpoint which policy or role evaluated the request.

</details>

<details>
<summary><strong>Issue 2:</strong> Missing or delayed telemetry in logs or Sentinel</summary>
<br>

- Verify connector/diagnostic settings, required administrative permissions, and log ingestion latency.
- Confirm the test activity matched the monitored scope and time window.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrative lockout during policy or role changes</summary>
<br>

- Use an excluded **break-glass** account to revert restrictive policies to **Report-only** or restore administrative eligibility.

</details>

> [!WARNING]
> **Architectural Safeguard:** Always stage new access controls in **Report-only** mode and maintain verified **break-glass** accounts before enforcing strict policies across broad scopes.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Identity, Conditional Access, or PIM configuration in Entra ID | `![Architecture Identity Config](./images/arch-identity-config.png)` |
| **Step 2** | Workload, data protection, or threat posture configuration | `![Architecture Workload Config](./images/arch-workload-config.png)` |
| **Validation** | Sign-in logs, audit logs, or Sentinel view showing end-to-end flow | `![Architecture Validation](./images/arch-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Mapping controls explicitly to **Zero Trust** principles helps ensure identity, privilege, data, and monitoring layers reinforce one another rather than creating silos.
- **Key Takeaway 2:** Documenting trust boundaries, **break-glass** safeguards, and validation evidence makes security architectures easier to review, operate, and scale.

---

## References

Microsoft Learn references.

- [Zero Trust Architecture and Deployment Guidance](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview)
- [Microsoft Security Documentation](https://learn.microsoft.com/en-us/security/)
- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/)
