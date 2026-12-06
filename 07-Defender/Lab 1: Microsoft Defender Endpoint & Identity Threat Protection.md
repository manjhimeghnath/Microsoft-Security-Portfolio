# Lab 1: Microsoft Defender Endpoint & Identity Threat Protection

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Defender](https://img.shields.io/badge/Microsoft%20Defender-XDR%20%26%20Security%20Portal-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/defender-xdr/)
[![Microsoft Entra ID](https://img.shields.io/badge/Identity%20%26%20Access-Microsoft%20Entra%20ID-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/)

---

## Lab Name & Objective

**Lab Name:** Microsoft Defender Endpoint & Identity Threat Protection  
**Objective:** Demonstrate how to configure threat protection and security posture policies in **Microsoft Defender** (across endpoints, identities, or cloud resources), validate alert and posture signals, and review incident telemetry alongside **Microsoft Entra ID** and **Microsoft Sentinel** in a **Zero Trust** environment.

> [!NOTE]
> **Lab Focus:** Protecting identities, devices, and cloud workloads—and feeding actionable security alerts and device/risk posture signals into **Zero Trust** access and investigation workflows.

---

## Business Requirement

Modern organizations face credential theft, endpoint compromise, misconfigurations, and lateral movement across hybrid and cloud environments. Customers need **Microsoft Defender** capabilities to detect threats early, enforce baseline security controls, surface device compliance and risk signals for **Conditional Access** and **Zero Trust**, and correlate alerts into incidents for rapid response.

> [!IMPORTANT]
> **Customer Value:** Operationalizes *Assume Breach* and *Verify Explicitly* by connecting endpoint/identity/cloud threat detection and device posture with **Microsoft Entra ID** access controls and **Microsoft Sentinel** / **Defender** incident triage.

---

## Prerequisites

- [x] **Azure Account** — Active Azure subscription for lab testing and cloud/workspace integration where applicable.
- [x] **Microsoft Entra ID** — Tenant integrated with your **Microsoft Defender** portal and test user/device identities.
- [x] **Administrator Access** — Appropriate **Security Administrator**, **Global Administrator**, or Defender/Azure management permissions, plus a test device/user account.

---

## Architecture

**Microsoft Defender** monitors endpoints, identities, and cloud resources to detect threats, assess security posture, and emit alerts/incidents and device or risk signals. Those signals support **Microsoft Entra ID** (**Conditional Access** device compliance and risk policies) and stream logs/alerts to **Microsoft Sentinel** for centralized monitoring and incident response.

```mermaid
flowchart LR
    Target(["💻 Endpoint / Identity / Cloud"]) --> Defender{"🛡️ Microsoft Defender<br/>Detection & Posture"}
    Defender --> EntraCA["🔐 Entra ID & Conditional Access<br/>Device Health & Risk Signals"]
    Defender --> Alerts(["🚨 Alerts & Incidents"])
    Alerts --> Sentinel(["📊 Microsoft Sentinel & SOC"])

    style Target fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Defender fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style EntraCA fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Alerts fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Sentinel fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
```

---

## Implementation Steps

### 1. Prepare Portal Access & Target Scope
1. Sign in to the **Microsoft Defender portal** (and/or **Azure portal** for cloud workload protection) with required administrator permissions.
2. Identify the target test scope (such as a test Windows/macOS device, test user identity, or test subscription/resource).

### 2. Configure Security Policy or Protection Rule
1. Navigate to the relevant **Settings / Configuration / Policies** section in **Microsoft Defender**.
2. Enable or configure the target protection setting, policy, or rule on the test scope (for example, antivirus/attack surface rule, identity protection/risk policy, or posture policy).
3. Save the configuration and allow policy sync/evaluation to complete.

### 3. Trigger Test Activity & Review Telemetry
1. Perform a controlled test action on the target scope (such as a simulated test alert/check, risk/sign-in test, or posture scan).
2. Open **Incidents & alerts** (or posture/inventory reports) to inspect generated findings, severity, and affected entities.

---

## Validation

How to verify success.

- [x] Confirm the configuration or policy is active and applied to the intended test scope without unintended disruption.
- [x] Verify expected alerts, posture statuses, or device/identity signals appear in the portal with accurate entity details.
- [x] Confirm downstream visibility in **Microsoft Entra ID** logs or **Microsoft Sentinel** if connected.

> [!TIP]
> **Verification Tip:** Always validate on an isolated test machine, test account, or non-production resource first, and clean up any test artifacts after verification.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Target device, user, or resource does not show up or policy is not applied</summary>
<br>

- Verify onboarding/enrollment status, network connectivity, and policy assignment scope.
- Allow time for policy refresh and check sync or agent health status.

</details>

<details>
<summary><strong>Issue 2:</strong> Alerts or posture findings do not appear immediately</summary>
<br>

- Confirm the protection feature or rule is enabled rather than in audit/disabled state, and allow a short processing window for telemetry ingestion.

</details>

<details>
<summary><strong>Issue 3:</strong> Insufficient permissions to view or modify settings</summary>
<br>

- Confirm your account holds the required **Microsoft Defender** / **Microsoft Entra ID** / **Azure RBAC** role permissions.

</details>

> [!WARNING]
> **Safe Testing:** Run threat detection or policy tests only in authorized lab/test environments and avoid disabling core protections on production systems without approval.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Defender policy or protection configuration view | `![Defender Policy Config](./images/defender-policy-config.png)` |
| **Step 2** | Target device, user, or resource scope and status | `![Defender Target Scope](./images/defender-target-scope.png)` |
| **Validation** | Generated alert, incident, or posture report view | `![Defender Validation](./images/defender-validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Combining **Microsoft Defender** threat/posture signals with **Microsoft Entra ID** access policies strengthens end-to-end **Zero Trust** enforcement across identities and endpoints.
- **Key Takeaway 2:** Clear naming, scoped test validation, and log/incident correlation make alerts faster to triage and reduce false-positive fatigue.

---

## References

Microsoft Learn references.

- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Defender for Endpoint Documentation](https://learn.microsoft.com/en-us/defender-endpoint/)
- [Microsoft Defender for Cloud Documentation](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
