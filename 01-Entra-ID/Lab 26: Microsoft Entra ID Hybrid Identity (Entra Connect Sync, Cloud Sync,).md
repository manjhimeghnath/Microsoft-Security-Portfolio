# Lab 26: Microsoft Entra ID Hybrid Identity (Entra Connect Sync, Cloud Sync, PHS, PTA & Seamless SSO)

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Hybrid%20Identity-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-phs)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Hybrid Identity (Entra Connect Sync, Cloud Sync, PHS, PTA & Seamless SSO)  
**Objective:** Demonstrate how to synchronize identities between on-premises **Active Directory Domain Services (AD DS)** and **Microsoft Entra ID** using **Microsoft Entra Connect Sync** or **Microsoft Entra Cloud Sync**, configure and validate hybrid sign-in (**Password Hash Synchronization**, **Pass-Through Authentication**, or **Seamless SSO**), stage related **Conditional Access** policies in **Report-only** mode first with **break-glass** emergency access accounts excluded, and verify sync, sign-in, and audit telemetry in **Entra Connect Health / Entra Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Connecting on-premises **AD DS** identities with **Microsoft Entra ID** under **Zero Trust** (*Verify Explicitly* and *Assume Breach*) while maintaining resilient authentication, **break-glass** exclusions, and full log visibility.

---

## Business Requirement

Many enterprises operate on-premises **Active Directory** alongside cloud workloads and need users to authenticate seamlessly across both without managing separate passwords or exposing on-premises credentials unnecessarily. Without careful planning of sync topology, authentication method (**PHS**, **PTA**, or **Seamless SSO**), and **Conditional Access** enforcement, hybrid environments risk authentication bottlenecks, leaked-credential blind spots, or administrative lockouts. Customers need a structured **Microsoft Entra Hybrid Identity** lab and monitoring baseline across **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Enables unified hybrid identity lifecycle and sign-in resilience, supports leaked-credential detection when **PHS** is active, and preserves full sign-in, sync, and audit telemetry in **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account & On-Premises AD DS** — Active tenant/subscription environment and a lab on-premises **Active Directory** domain/server with **Microsoft Entra Connect Sync** or **Microsoft Entra Cloud Sync** agent connectivity.
- [x] **Microsoft Entra ID** — Tenant configured for hybrid identity synchronization (and **Microsoft Entra ID P1/P2** where **Conditional Access** or **ID Protection** policies are evaluated), plus a test synced user account.
- [x] **Administrator Access** — **Hybrid Identity Administrator** or **Global Administrator** permissions (and local/domain permissions required for the sync/agent test environment), plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

On-premises **AD DS** objects and attributes synchronize into **Microsoft Entra ID** via **Microsoft Entra Connect Sync** or **Microsoft Entra Cloud Sync**. When a hybrid user signs in, **Microsoft Entra ID** authenticates via **Password Hash Synchronization (PHS)**, **Pass-Through Authentication (PTA)** (with **Seamless SSO** where configured) and evaluates **Conditional Access** (staged via **Report-only** before **On**, with **break-glass** accounts excluded), streaming sync, sign-in, and audit events to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    AD(["🏢 On-Premises AD DS<br/>Users & Attributes"]) --> Sync["🔄 Entra Connect Sync /<br/>Entra Cloud Sync Agent"]
    Sync --> EntraID["☁️ Microsoft Entra ID<br/>PHS / PTA / Seamless SSO"]
    EntraID --> CA{"🛡️ Conditional Access<br/>& Break-Glass Exclusions"}
    CA -->|"Permitted"| App(["🌐 Cloud App / M365"])
    CA -->|"Denied"| Block(["🚫 Access Blocked"])
    Sync --> Logs(["📊 Sync, Sign-In & Audit Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style AD fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Sync fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style EntraID fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Confirm Break-Glass Exclusions & Verify Sync Configuration
1. Sign in to the **Microsoft Entra admin center** as a **Hybrid Identity Administrator** or **Global Administrator**, and verify two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **Entra ID > Entra Connect > Connect sync** (or **Cloud sync**) and verify synchronization status, agent health, and your chosen sign-in method (**Password hash synchronization**, **Pass-through authentication**, and/or **Seamless single sign-on**).

### 2. Validate Synced Test Account & Stage Conditional Access in Report-Only Mode First
1. Confirm your test user account is synchronized from on-premises **AD DS** into **Microsoft Entra ID** (`On-premises sync enabled = Yes`) with expected attributes.
2. If applying a **Conditional Access** policy to the hybrid test user/group (excluding **break-glass** accounts), save the policy in **Report-only** mode first to inspect evaluation results, then switch **Enable policy** to **On** for the test scope.

### 3. Test Hybrid Sign-In & Inspect Logs
1. Sign in with the hybrid test user to a cloud application and observe the authentication and **Conditional Access** result.
2. Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** (including **Authentication details** and **Conditional Access**), **Audit logs**, and sync/health logs (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm the test user synchronizes cleanly from **AD DS** to **Microsoft Entra ID** and the sync/agent health shows active status without sync errors.
- [x] Verify hybrid sign-in (**PHS**, **PTA**, or **Seamless SSO**) and **Conditional Access** evaluation (staged in **Report-only** mode first before **On**) work as expected while **break-glass** accounts remain excluded.
- [x] Inspect **Entra Sign-in logs**, **Audit logs**, and sync/health monitoring (plus **Microsoft Sentinel** if connected) to confirm sign-in, sync, and policy telemetry are recorded.

> [!TIP]
> **Verification Tip:** In **Sign-in logs**, check **Authentication details** to confirm how authentication succeeded (such as cloud/PHS vs. PTA/Seamless SSO) and check the **Conditional Access** tab for policy evaluation.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> User attribute or account changes are not appearing in Microsoft Entra ID</summary>
<br>

- Check **Entra Connect Sync** or **Entra Cloud Sync** agent status, verify the object is inside the scoped OU/sync rule, and review sync error/audit logs for attribute or conflict errors.

</details>

<details>
<summary><strong>Issue 2:</strong> Hybrid sign-in fails or prompts unexpectedly</summary>
<br>

- Verify the configured authentication method (**PHS**, **PTA**, or **Seamless SSO**) is active and healthy, check agent/network availability for **PTA**, and review **Sign-in logs** and **Conditional Access** evaluation.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during hybrid or Conditional Access testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Hybrid & Lockout Safeguard:** Test sync and authentication changes on a dedicated lab OU and test account first, keep cloud-only **break-glass** emergency access accounts cloud-native and excluded from restrictive policies, and stage **Conditional Access** policies in **Report-only** mode before switching to **On**.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Entra Connect / Cloud Sync** status and hybrid sign-in method configuration | `![Entra Hybrid Sync Status](./images/entra-hybrid-sync-status.png)` |
| **Step 2** | Synced test user and **Conditional Access** policy in **Report-only** / **On** states | `![Entra Hybrid User & CA](./images/entra-hybrid-user-ca.png)` |
| **Validation** | **Sign-in logs** (**Authentication details** & **Conditional Access**) and **Audit logs** | `![Entra Hybrid Validation Logs](./images/entra-hybrid-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Selecting the right hybrid sync engine (**Entra Connect Sync** or **Entra Cloud Sync**) and sign-in method (**PHS**, **PTA**, or **Seamless SSO**) aligns identity continuity with security and operational resilience requirements.
- **Key Takeaway 2:** Pairing **Report-only** **Conditional Access** staging, **break-glass** exclusions, and **Sign-in / Audit / Sync / Sentinel** logs keeps hybrid identity operations safe and auditable.

---

## References

Microsoft Learn references.

- [What is password hash synchronization with Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-phs)
- [Microsoft Entra Connect: Pass-through Authentication](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-pta)
- [What is Microsoft Entra Cloud Sync?](https://learn.microsoft.com/en-us/entra/identity/cloud-sync/what-is-cloud-sync)
