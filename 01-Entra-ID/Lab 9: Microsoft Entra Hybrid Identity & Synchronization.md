# Lab 9: Microsoft Entra Hybrid Identity & Synchronization (Cloud Sync / Entra Connect)

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Hybrid%20Identity%20%26%20Sync-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Hybrid Identity & Synchronization (Cloud Sync / Entra Connect)  
**Objective:** Demonstrate how to connect an on-premises **Active Directory** environment to **Microsoft Entra ID** using **Microsoft Entra Cloud Sync** (or **Entra Connect Sync**), scope organizational units (OUs) and attributes for synchronization, apply **Conditional Access** and **break-glass** safeguards to hybrid users, and verify directory synchronization and sign-in events in **Entra Provisioning / Audit / Sign-in Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Bridging on-premises **Active Directory** identities into **Microsoft Entra ID** under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) with scoped OU sync, **Report-only** policy staging, and **break-glass** exclusions.

---

## Business Requirement

Many enterprises run hybrid environments where user identities are authored in on-premises **Active Directory** while applications, **Conditional Access**, and cloud security live in **Microsoft Entra ID**. Without controlled synchronization and cloud authentication/governance, organizations face manual account duplication, out-of-scope OU exposure, or authentication gaps. Customers need **Microsoft Entra Hybrid Identity** synchronization to keep directory identities aligned automatically while enforcing cloud policy controls and auditability.

> [!IMPORTANT]
> **Customer Value:** Automates identity lifecycle alignment between on-premises **Active Directory** and **Microsoft Entra ID**, limits synced scope to intended OUs/attributes, and feeds synchronization, sign-in, and audit telemetry into **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active Azure tenant/subscription environment (and lab VM/network connectivity if hosting an on-premises Active Directory lab).
- [x] **Microsoft Entra ID** — Tenant configured for hybrid identity synchronization and **Microsoft Entra ID P1** (or P2) where **Conditional Access** policies are applied, plus a verified custom domain where applicable.
- [x] **Administrator Access** — **Hybrid Identity Administrator** or **Global Administrator** permissions in **Microsoft Entra ID** and domain/enterprise admin permissions in the test **Active Directory** environment, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

On-premises **Active Directory** objects (users and attributes within scoped OUs) are synchronized to **Microsoft Entra ID** via **Microsoft Entra Cloud Sync** (provisioning agent) or **Entra Connect Sync**. Synchronized hybrid identities authenticate to cloud apps through **Microsoft Entra ID**, are evaluated by **Conditional Access** (staged in **Report-only** mode before switching to **On**, with **break-glass** accounts excluded), and emit synchronization, sign-in, and audit events to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    OnPremAD(["🏢 On-Premises Active Directory<br/>Scoped OUs & User Attributes"]) --> SyncAgent["🔄 Entra Cloud Sync /<br/>Entra Connect Sync"]
    SyncAgent --> EntraID["🔐 Microsoft Entra ID<br/>Hybrid User Identity"]
    EntraID --> CA{"🛡️ Conditional Access<br/>& Break-Glass Exclusions"}
    CA -->|"Permitted"| App(["☁️ Cloud App / Resource"])
    CA -->|"Denied"| Block(["🚫 Access Blocked"])
    SyncAgent --> Logs(["📊 Provisioning, Audit & Sign-In Logs"])
    EntraID --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style OnPremAD fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style SyncAgent fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style EntraID fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Prepare Scoped OU, Verify Domain & Confirm Break-Glass Accounts
1. In your on-premises **Active Directory** test environment, place the test user inside a dedicated **Organizational Unit (OU)** (for example, `OU=Lab-Hybrid-Users,...`) so synchronization stays tightly scoped.
2. In the **Microsoft Entra admin center**, verify your custom domain (under **Identity > Domains**) and confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies.

### 2. Configure Cloud Sync (or Entra Connect Sync) for the Target OU
1. In the **Microsoft Entra admin center**, navigate to **Entra ID > Entra Connect > Cloud sync** (or open your **Entra Connect** synchronization configuration).
2. Install/verify the provisioning agent on the domain-joined lab host if not already deployed, then create a **Cloud sync** configuration targeting your **Active Directory** domain and selecting only the scoped test OU (`OU=Lab-Hybrid-Users`).
3. Enable the configuration so initial and delta synchronization runs for the scoped test user.

### 3. Validate Hybrid Sign-In & Conditional Access Evaluation
1. Confirm the synchronized test user appears under **Users > All users** with `On-premises sync enabled = Yes`.
2. Sign in with the test user and verify any related **Conditional Access** policy is tested in **Report-only** mode before switching to **On** for the test scope.

---

## Validation

How to verify success.

- [x] Confirm the on-premises test user synchronizes into **Microsoft Entra ID** (`On-premises sync enabled = Yes`) with expected attributes and no unintended OUs or accounts synced.
- [x] Verify the test user signs in successfully and **Conditional Access** (staged in **Report-only** mode first before **On**) evaluates as expected while **break-glass** accounts remain excluded.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Provisioning logs**, **Audit logs**, and **Sign-in logs** (plus **Microsoft Sentinel** if connected) to confirm sync runs, directory updates, and sign-in events are logged.

> [!TIP]
> **Verification Tip:** Check **Entra Connect > Cloud sync > Configuration** status and **Provisioning logs** right after making an OU or attribute change in **Active Directory** to verify sync health and error details.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> User does not appear in Microsoft Entra ID after synchronization</summary>
<br>

- Verify the user resides inside a selected **OU** in the sync configuration and is not filtered out by group/attribute rules.
- Check agent connectivity/health status and review **Provisioning logs** or synchronization errors.

</details>

<details>
<summary><strong>Issue 2:</strong> Sign-in fails with UPN, domain, or authentication error</summary>
<br>

- Confirm the user's **UserPrincipalName (UPN)** suffix matches a verified domain in **Microsoft Entra ID** and review **Sign-in logs** for authentication or **Conditional Access** details.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or sync testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Scope & Lockout Safeguard:** Always scope initial synchronization to a dedicated test OU rather than broad directory roots, keep **break-glass** emergency access accounts cloud-only and excluded from restrictive policies, and test **Conditional Access** changes in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Scoped test OU in Active Directory and verified domain / break-glass exclusions | `![Hybrid OU and Domain](./images/entra-hybrid-ou-domain.png)` |
| **Step 2** | **Microsoft Entra Cloud Sync** (or **Entra Connect**) configuration and agent status | `![Entra Cloud Sync Config](./images/entra-cloud-sync-config.png)` |
| **Validation** | Synchronized user in Entra ID plus Provisioning, Audit, and Sign-in logs | `![Hybrid Sync Validation](./images/entra-hybrid-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Scoping synchronization to dedicated OUs and validating **Provisioning logs** keeps hybrid directories clean and prevents accidental provisioning of unintended accounts.
- **Key Takeaway 2:** Pairing hybrid identity sync with **Report-only** **Conditional Access** staging, **break-glass** exclusions, and **Audit / Sign-in / Sentinel** logs ensures safe cloud access control.

---

## References

Microsoft Learn references.

- [What is Microsoft Entra Cloud Sync?](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync)
- [What is Microsoft Entra Connect and Entra Connect v2?](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect)
- [Plan a hybrid identity deployment in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/hybrid/whatis-hybrid-identity)
