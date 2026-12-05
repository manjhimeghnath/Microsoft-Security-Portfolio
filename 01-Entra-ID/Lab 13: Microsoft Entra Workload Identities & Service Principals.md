# Lab 13: Microsoft Entra Workload Identities & Service Principals

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Use%20Least%20Privilege%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Workload%20Identities-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Workload Identities & Service Principals  
**Objective:** Demonstrate how to provision and govern **Workload Identities** (**Service Principals** / **Managed Identities**) in **Microsoft Entra ID**, enforce **Least Privilege** permissions, apply **Conditional Access for workload identities** (staged in **Report-only** mode first with **break-glass** emergency access accounts excluded), and verify workload sign-in, credential/role, and audit events in **Entra Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Applying **Zero Trust** (*Verify Explicitly*, *Use Least Privilege*, and *Assume Breach*) to non-human **Workload Identities** so automation, apps, and services do not rely on standing secrets or overly broad permissions.

---

## Business Requirement

Applications, scripts, pipelines, and cloud services often authenticate as **Workload Identities** (service principals or managed identities) with long-lived secrets or broad directory/Azure permissions. If a workload secret leaks or an over-privileged service principal is abused, attackers can pivot across cloud resources silently. Customers need **Microsoft Entra Workload Identities** governance to scope permissions to least privilege, evaluate workload risk/access policies safely, and audit workload activity in **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Reduces non-human identity blast radius, minimizes secret sprawl and standing over-permissioning, and provides clear audit and sign-in telemetry for security monitoring and compliance.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for workload identity, permission scoping, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with workload identity / service principal management and **Microsoft Entra ID P1** (or P2) where **Conditional Access for workload identities** or risk/policy controls are evaluated, plus a test service principal or managed identity.
- [x] **Administrator Access** — **Application Administrator**, **Cloud Application Administrator**, **Privileged Role Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

A non-human **Workload Identity** (**Service Principal** or **Managed Identity**) authenticates to **Microsoft Entra ID** and requests access to a target resource or API. **Microsoft Entra ID** checks scoped permissions/role assignments and **Conditional Access for workload identities** (staged via **Report-only** before switching to **On**, with **break-glass** accounts excluded), grants or blocks access, and streams workload sign-in, audit, and policy events to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Workload(["🤖 Workload Identity<br/>Service Principal / Managed ID"]) --> EntraWL["🔐 Microsoft Entra ID<br/>Workload Auth & Permissions"]
    EntraWL --> CAWL{"🛡️ Workload Conditional Access<br/>& Least-Privilege Scope"}
    CAWL -->|"Permitted"| Resource(["☁️ Target API / Cloud Resource"])
    CAWL -->|"Denied"| Block(["🚫 Access Blocked"])
    EntraWL --> Logs(["📊 Workload Sign-In & Audit Logs"])
    CAWL --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style Workload fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraWL fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CAWL fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Resource fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Inspect / Create Test Workload Identity & Verify Break-Glass Accounts
1. Sign in to the **Microsoft Entra admin center** with required administrative privileges.
2. Navigate to **Entra ID > Enterprise apps** (or **Identity > Applications > App registrations** / **Managed identities**) and create or select a dedicated lab **service principal** or **managed identity** with a clear owner.
3. Confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.

### 2. Scope Least-Privilege Permissions & Stage Workload Policy in Report-Only Mode
1. Review the workload identity's **API permissions** and/or **Role assignments** to ensure access is scoped to **Least Privilege** rather than broad tenant/directory roles.
2. If configuring **Conditional Access for workload identities** (under **Protection > Conditional Access > Policies**), target the test service principal/workload identity, save in **Report-only** mode first to inspect evaluation results, and then switch **Enable policy** to **On** for the test scope.

### 3. Trigger Workload Authentication & Inspect Telemetry
1. Run a controlled test authentication or resource access using the workload identity.
2. Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs > Service principal sign-ins** (as well as **Audit logs** and **Microsoft Sentinel** if connected) to verify authentication and policy evaluation.

---

## Validation

How to verify success.

- [x] Confirm the workload identity (**Service Principal** or **Managed Identity**) has an assigned owner, scoped **Least Privilege** permissions, and no unnecessary high-privilege standing roles.
- [x] Verify **Conditional Access for workload identities** (tested in **Report-only** mode first before **On**) evaluates as expected while **break-glass** accounts remain excluded.
- [x] Inspect **Service principal sign-ins** and **Audit logs** (plus **Microsoft Sentinel** if connected) to confirm workload sign-in, permission/credential, and policy events are recorded accurately.

> [!TIP]
> **Verification Tip:** Check **Sign-in logs > Service principal sign-ins** (not just interactive user sign-ins) after running a workload test to see token issuance, IP/location details, and workload policy evaluation.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Workload identity access is denied or fails
