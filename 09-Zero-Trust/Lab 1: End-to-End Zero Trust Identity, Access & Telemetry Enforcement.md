# Lab 1: End-to-End Zero Trust Identity, Access & Telemetry Enforcement

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Conditional%20Access%20%26%20PIM-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Microsoft Sentinel](https://img.shields.io/badge/Monitoring-Sentinel%20%26%20Audit%20Logs-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/azure/sentinel/overview)

---

## Lab Name & Objective

**Lab Name:** End-to-End Zero Trust Identity, Access & Telemetry Enforcement  
**Objective:** Demonstrate how to apply the three **Zero Trust** principles—**Verify Explicitly**, **Use Least Privilege**, and **Assume Breach**—across **Microsoft Entra ID** by pairing signal-driven **Conditional Access** and **MFA** with just-in-time (**PIM**) role activation, **break-glass** exclusions, **Report-only** testing, and centralized **Audit / Sign-In / Sentinel** monitoring.

> [!NOTE]
> **Lab Focus:** Connecting identity authentication, scoped least-privilege access, and continuous telemetry into a cohesive **Zero Trust** access architecture.

---

## Business Requirement

Traditional perimeter security assumes everything inside the network is trustworthy, leaving cloud identities, privileged roles, and remote sessions exposed once an initial credential or session is compromised. Customers need a practical **Zero Trust** approach that explicitly verifies every access request, minimizes standing privileges, excludes emergency accounts safely, tests policy changes before enforcement, and monitors sign-in and audit events continuously.

> [!IMPORTANT]
> **Customer Value:** Reduces blast radius, prevents unauthorized privilege escalation or account takeover, and provides end-to-end visibility for compliance and security operations.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment for identity and monitoring lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with required licensing (such as Entra ID P1/P2 for Conditional Access and PIM features) and test user/admin accounts.
- [x] **Administrator Access** — Appropriate **Conditional Access Administrator**, **Privileged Role Administrator**, or **Global Administrator** permissions, plus at least two excluded **break-glass** emergency access accounts.

---

## Architecture

An identity requests access to a cloud application or administrative role through **Microsoft Entra ID**. **Zero Trust** enforcement evaluates **Conditional Access** signals (**MFA**, device/location/risk) and **Report-only** / **On** policy state while keeping **break-glass** accounts excluded, enforces **Least Privilege** via scoped **RBAC** and time-bound **PIM** activation, and streams sign-in/audit/alert events to **Audit Logs** and **Microsoft Sentinel** to support **Assume Breach** detection and response.

```mermaid
flowchart LR
    User(["👤 Identity / Admin"]) --> CA{"🛡️ Verify Explicitly<br/>Conditional Access & MFA"}
    CA -->|"Deny / Risk"| Block(["🚫 Access Blocked"])
    CA -->|"Verified"| JIT{"⏳ Use Least Privilege<br/>Scoped RBAC & PIM JIT"}
    JIT --> App(["☁️ Governed App / Resource"])
    CA --> Telemetry(["📊 Assume Breach<br/>Entra Logs & Sentinel"])
    JIT --> Telemetry

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style JIT fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Telemetry fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
```

---

## Implementation Steps

### 1. Prepare Break-Glass Accounts & Least-Privilege Scope
1. Sign in to the **Microsoft Entra admin center** with required administrative privileges.
2. Verify two cloud-only **break-glass** emergency access accounts are excluded from restrictive policies and covered by sign-in alerts.
3. Scope test assignments to dedicated groups or **eligible** **PIM** roles rather than broad standing privileges.

### 2. Stage Policy in `Report-only` Mode & Enforce Controls
1. Create a **Conditional Access** policy targeting a test group and application, requiring **MFA** (or defined grant/session controls), and **Exclude** break-glass accounts.
2. Save the policy in **Report-only** mode first, review sign-in log evaluation results, and then switch the policy to **On** for the test scope.
3. Validate just-in-time (**PIM**) role activation or scoped access on the test account.

### 3. Monitor Telemetry & Audit Outcomes
1. Execute permitted and blocked test sign-ins or role elevations using your test identities.
2. Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** and **Audit logs** (and **Microsoft Sentinel** if connected) to verify policy enforcement and event recording.

---

## Validation

How to verify success.

- [x] Confirm **Verify Explicitly** works: test sign-ins trigger expected **MFA** / **Conditional Access** grant or block behavior and appear accurately in **Sign-in logs**.
- [x] Confirm **Use Least Privilege** works: privileges are scoped and time-bound (such as eligible/JIT **PIM** elevation) rather than standing.
- [x] Confirm **Assume Breach** readiness: sign-in, audit, and policy events are logged for investigation, and **break-glass** accounts remain excluded from restrictive blocks.

> [!TIP]
> **Verification Tip:** Always validate new rules in **Report-only** mode and test with non-privileged and privileged test accounts before rolling out broadly.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Conditional Access or MFA policy does not apply as expected</summary>
<br>

- Check whether the policy is in **Report-only** or **On** mode, and verify user/group inclusions, exclusions, target resources, and conditions in **Sign-in logs**.

</details>

<details>
<summary><strong>Issue 2:</strong> Privileged elevation fails or lacks required approval/MFA</summary>
<br>

- Verify **PIM** eligibility vs. active assignment, required authentication methods, justification/ticket fields, and approver assignments.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy testing</summary>
<br>

- Sign in with an excluded **break-glass** account and set the restrictive policy back to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Prevent Lockouts:** Never roll out strict **Conditional Access** or **PIM** changes to all administrators at once without **Report-only** testing and verified **break-glass** exclusions.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Break-glass exclusions and least-privilege / PIM role setup | `![Zero Trust Scope & PIM](./images/zt-scope-pim.png)` |
| **Step 2** | Conditional Access policy evaluation in Report-only and On modes | `![Zero Trust CA Policy](./images/zt-ca-policy.png)` |
| **Validation** | Sign-in logs, audit logs, or Sentinel telemetry confirming enforcement | `![Zero Trust Validation](./images/zt-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Zero Trust works best as layered controls—combining **Conditional Access** verification, **Least Privilege** role/access scoping, and **Audit / Sentinel** telemetry—rather than relying on a single gate.
- **Key Takeaway 2:** Testing in **Report-only** mode and maintaining **break-glass** exclusions protect operational continuity while tuning policies for real-world identity signals.

---

## References

Microsoft Learn references.

- [What is Zero Trust?](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview)
- [Plan a Conditional Access deployment](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access)
- [Microsoft Entra Privileged Identity Management Overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
