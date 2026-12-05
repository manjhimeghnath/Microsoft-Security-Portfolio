# Lab 14: Microsoft Entra Cross-Tenant Access Settings & Multi-Tenant Governance

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Cross--Tenant%20Access-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Cross-Tenant Access Settings & Multi-Tenant Governance  
**Objective:** Demonstrate how to configure **Cross-Tenant Access Settings** (default baseline and partner tenant-specific inbound/outbound policies, including trusting external **MFA** and device compliance claims) in **Microsoft Entra ID**, test cross-tenant B2B access alongside **Conditional Access** (staged in **Report-only** mode first with **break-glass** emergency access accounts excluded), and verify cross-tenant sign-in and audit events in **Entra Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Governing inbound and outbound tenant-to-tenant collaboration under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) so external partner access is explicitly scoped rather than left wide open by default.

---

## Business Requirement

Organizations frequently collaborate with external partner tenants, subsidiaries, or vendors—and employees may also attempt to authenticate into external tenants using corporate identities. Leaving default cross-tenant settings unrestricted allows uncontrolled inbound/outbound B2B collaboration, while forcing duplicate MFA prompts on trusted partner users hurts productivity. Customers need **Microsoft Entra Cross-Tenant Access Settings** to define baseline restrictions, configure partner-specific trust rules (such as trusting partner **MFA** or compliant device claims), and monitor cross-tenant activity in **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Establishes explicit tenant-to-tenant trust boundaries, prevents unauthorized outbound or inbound B2B sprawl, reduces duplicate MFA friction for trusted partner tenants, and preserves full cross-tenant audit visibility.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for external identity, cross-tenant policy, and logging lab testing.
- [x] **Microsoft Entra ID** — Primary resource tenant configured with **External Identities > Cross-tenant access settings** and **Microsoft Entra ID P1** (or P2) where Conditional Access policies are evaluated, plus a partner/external test tenant ID and external test user.
- [x] **Administrator Access** — **Security Administrator** or **Global Administrator** permissions in the resource tenant, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

An external user from a partner **Microsoft Entra** tenant requests access to an application or resource in the host tenant. **Microsoft Entra ID** evaluates **Cross-Tenant Access Settings** (partner-specific organizational settings or default inbound/outbound settings, including **Trust settings** for external **MFA** and device claims) alongside **Conditional Access** (staged via **Report-only** before switching to **On**, with **break-glass** accounts excluded), grants or blocks access, and streams cross-tenant sign-in and audit events to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    PartnerUser(["🌐 Partner Tenant User"]) --> XTAS{"🔐 Cross-Tenant Access Settings<br/>Inbound / Outbound & Trust Claims"}
    XTAS -->|"Blocked by Tenant Rule"| Block(["🚫 Access Blocked"])
    XTAS -->|"Allowed & Claims Evaluated"| CA{"🛡️ Conditional Access<br/>& Break-Glass Exclusions"}
    CA -->|"Permitted"| App(["☁️ Host Tenant App / Resource"])
    CA -->|"Denied"| Block
    XTAS --> Logs(["📊 Cross-Tenant Sign-In & Audit Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style PartnerUser fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style XTAS fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Review Default Cross-Tenant Settings & Verify Break-Glass Exclusions
1. Sign in to the **Microsoft Entra admin center** as a **Security Administrator** or **Global Administrator**.
2. Navigate to **External Identities > Cross-tenant access settings > Default settings** and review **Inbound access settings** and **Outbound access settings** (scoping B2B collaboration and B2B direct connect rules to fit your baseline).
3. Confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.

### 2. Add Partner Organization & Configure Inbound / Trust Settings
1. Open **Cross-tenant access settings > Organizational settings > + Add organization** and enter the partner test tenant's **Tenant ID** or verified domain.
2. Select the added partner organization to customize **Inbound access** (scoping allowed external users/groups and target applications) and **Trust settings** (such as **Trust multifactor authentication from Microsoft Entra tenants** and/or **Trust compliant devices** for lab validation).
3. Verify any related **Conditional Access** policy targeting external/guest users is staged in **Report-only** mode first before switching **Enable policy** to **On**.

### 3. Test Cross-Tenant Sign-In & Inspect Logs
1. Sign in with the external partner test user against a scoped resource/application in the host tenant (and compare against an unapproved external tenant if testing default blocks).
2. Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** (filtering by `Cross-tenant access type` / `Home tenant ID`) and **Audit logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm **Default settings** and partner **Organizational settings** under **Cross-tenant access settings** reflect the intended inbound/outbound and **Trust settings** configuration.
- [x] Verify the approved partner user signs in as expected—honoring trusted external **MFA** claims where configured—while unapproved cross-tenant access is blocked, and **break-glass** accounts remain excluded.
- [x] Inspect **Sign-in logs** (checking `Home tenant ID`, `Resource tenant ID`, `Cross-tenant access type`, and **Conditional Access** evaluation) and **Audit logs** (plus **Microsoft Sentinel** if connected) to confirm complete telemetry.

> [!TIP]
> **Verification Tip:** Add the **Cross-tenant access type** and **Home tenant ID** columns in **Entra Sign-in logs** to quickly distinguish home-tenant sign-ins from B2B collaboration and cross-tenant sessions.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Partner user is blocked immediately with a cross-tenant access policy error</summary>
<br>

- Check both **Organizational settings** (for the specific partner Tenant ID) and **Default settings** under **Cross-tenant access settings** to confirm inbound B2B collaboration is allowed for the user/group and target application.

</details>

<details>
<summary><strong>Issue 2:</strong> Partner user is prompted again for MFA despite enabling MFA trust</summary>
<br>

- Verify **Trust multifactor authentication from Microsoft Entra tenants** is enabled in the host tenant's **Trust settings** for that partner organization and confirm the user actually satisfied MFA in their home tenant.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or cross-tenant testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Tenant Boundary & Lockout Safeguard:** Tightening **Default settings** (especially outbound restrictions) affects all unconfigured external tenants—test partner-specific **Organizational settings** first, stage **Conditional Access** changes in **Report-only** mode, and keep cloud-only **break-glass** accounts excluded.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Cross-tenant access settings > Default settings** inbound/outbound baseline | `![Cross-Tenant Default Settings](./images/entra-xtas-default.png)` |
| **Step 2** | Partner **Organizational settings** and **Trust settings** (MFA/device trust) | `![Cross-Tenant Partner Trust](./images/entra-xtas-partner-trust.png)` |
| **Validation** | **Sign-in logs** showing `Home tenant ID`, `Cross-tenant access type`, and **Audit logs** | `![Cross-Tenant Validation Logs](./images/entra-xtas-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** **Cross-Tenant Access Settings** let organizations replace broad implicit external trust with explicit per-partner inbound, outbound, and **MFA/device trust** controls.
- **Key Takeaway 2:** Combining cross-tenant rules with **Report-only** **Conditional Access** staging, **break-glass** exclusions, and **Cross-tenant access type** log visibility keeps external collaboration both secure and auditable.

---

## References

Microsoft Learn references.

- [Cross-tenant access overview](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview)
- [Configure cross-tenant access settings for B2B collaboration](https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-settings-b2b-collaboration)
- [Multitenant organization capabilities in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/multi-tenant-organizations/overview)
