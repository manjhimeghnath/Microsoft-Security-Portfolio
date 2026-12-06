# Lab 1: Microsoft Sentinel Log Ingestion & Threat Detection

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-Cloud%20SIEM%20%26%20SOAR-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/azure/sentinel/overview)
[![Microsoft Entra ID](https://img.shields.io/badge/Identity%20Telemetry-Microsoft%20Entra%20ID-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/)

---

## Lab Name & Objective

**Lab Name:** Microsoft Sentinel Log Ingestion & Threat Detection  
**Objective:** Demonstrate how to onboard **Microsoft Sentinel** onto a **Log Analytics workspace**, connect **Microsoft Entra ID** sign-in and audit log data connectors, and run a **Kusto Query Language (KQL)** detection/hunting query and analytics rule to monitor identity and access events.

> [!NOTE]
> **Lab Focus:** Centralizing identity and security telemetry in **Microsoft Sentinel** to support continuous monitoring, threat detection, and investigation in a **Zero Trust** architecture.

---

## Business Requirement

Organizations with distributed cloud identities, **Conditional Access** policies, **RBAC** roles, and **PIM** elevations generate high volumes of sign-in and audit events across scattered logs. Customers need **Microsoft Sentinel** as a cloud-native SIEM/SOAR platform to aggregate telemetry, detect suspicious sign-ins or privilege changes quickly, correlate events across identity and cloud resources, and maintain an auditable security investigation trail.

> [!IMPORTANT]
> **Customer Value:** Operationalizes the *Assume Breach* principle by providing centralized visibility, KQL-driven threat hunting/alerting, and streamlined incident triage across **Microsoft Entra ID** and cloud workloads.

---

## Prerequisites

- [x] **Azure Account** — Active Azure subscription with permissions to create or manage a **Log Analytics workspace** and enable **Microsoft Sentinel**.
- [x] **Microsoft Entra ID** — Tenant configured with sign-in and audit log generation (such as test sign-ins, MFA challenges, or role/policy activity).
- [x] **Administrator Access** — Azure **Contributor** (or **Microsoft Sentinel Contributor**) role on the target resource group/workspace, plus **Security Administrator** or **Global Administrator** permissions in **Microsoft Entra ID** to enable data connectors.

---

## Architecture

Identity and access events from **Microsoft Entra ID** (sign-ins, **Conditional Access** evaluations, **MFA**, **RBAC/PIM**, and governance changes) stream through data connectors into an **Azure Log Analytics workspace** backing **Microsoft Sentinel**. Security analysts query tables (`SigninLogs`, `AADNonInteractiveUserSignInLogs`, `AuditLogs`) using **KQL**, trigger **Analytics Rules / Incidents**, and investigate activity from the Sentinel portal.

```mermaid
flowchart LR
    EntraID(["🔐 Microsoft Entra ID<br/>Sign-In, MFA, CA, RBAC/PIM"]) --> Connector["🔌 Sentinel Data Connector"]
    Connector --> LAW[("🗄️ Log Analytics Workspace<br/>SigninLogs & AuditLogs")]
    LAW --> Sentinel{"🚨 Microsoft Sentinel<br/>KQL Queries & Analytics"}
    Sentinel --> Incident(["📋 Incidents & Investigation"])
    Sentinel --> Response(["🛡️ SOC Triage & Remediation"])

    style EntraID fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Connector fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style LAW fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Sentinel fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Incident fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Response fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Provision Log Analytics & Enable Microsoft Sentinel
1. Sign in to the **Azure portal** and create or select a **Log Analytics workspace** in your target resource group and region.
2. Search for and open **Microsoft Sentinel**, click **+ Create** (or **Add**), and attach **Microsoft Sentinel** to your **Log Analytics workspace**.

### 2. Connect Microsoft Entra ID Data Connector
1. Inside **Microsoft Sentinel**, navigate to **Configuration > Data connectors**.
2. Select the **Microsoft Entra ID** connector and open the connector page.
3. Verify prerequisites and select the log types to ingest (such as **Sign-in logs** and **Audit logs**), then apply/enable the connection.

### 3. Run KQL Validation Query & Configure Detection Rule
1. Trigger a test sign-in or administrative change in **Microsoft Entra ID** (for example, a test user sign-in or policy/role update).
2. In **Microsoft Sentinel**, open **General > Logs** and run a KQL query against `SigninLogs` or `AuditLogs`:
   ```kql
   SigninLogs
   | where TimeGenerated > ago(24h)
   | project TimeGenerated, UserPrincipalName, AppDisplayName, ResultType, ConditionalAccessStatus, IPAddress
   | order by TimeGenerated desc
   ```
3. Optionally, go to **Configuration > Analytics** and create a scheduled **Analytics rule** based on your KQL logic to generate **Incidents** on matching events.

---

## Validation

How to verify success.

- [x] Confirm **Microsoft Sentinel** is active on the **Log Analytics workspace** and the **Microsoft Entra ID** data connector shows a connected/ingesting state.
- [x] Verify test identity events appear in **Logs** (`SigninLogs` and `AuditLogs`) with accurate timestamps, user/app details, and status codes.
- [x] Confirm any configured **Analytics rule** or **Logs** query returns expected results without syntax or permission errors.

> [!TIP]
> **Verification Tip:** Allow a few minutes for newly generated **Entra ID** sign-in or audit events to ingest into **Log Analytics** before running your initial KQL check.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> KQL query returns no rows or stale data</summary>
<br>

- Confirm the **TimeGenerated** filter window (for example, `ago(24h)`) covers when test events occurred and allow a short ingestion delay.
- Verify the **Microsoft Entra ID** data connector is enabled for the specific table (`SigninLogs` vs. `AuditLogs`) and check workspace ingestion health.

</details>

<details>
<summary><strong>Issue 2:</strong> Permission denied when enabling connector or viewing logs</summary>
<br>

- Confirm your account holds **Microsoft Sentinel Contributor** / **Contributor** on the workspace and **Global Administrator** or **Security Administrator** in **Microsoft Entra ID** for connector consent.

</details>

<details>
<summary><strong>Issue 3:</strong> KQL query syntax or schema error</summary>
<br>

- Check column names and data types in the **Logs** schema pane (`SigninLogs` vs. `AuditLogs`) and verify pipe (`|`) operators and time filters.

</details>

> [!WARNING]
> **Cost & Scope Awareness:** Review log retention and data ingestion settings on your **Log Analytics workspace** when onboarding high-volume log sources in lab or production environments.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Microsoft Sentinel attached to the Log Analytics workspace | `![Sentinel Workspace](./images/sentinel-workspace.png)` |
| **Step 2** | Microsoft Entra ID data connector enabled in Sentinel | `![Entra Data Connector](./images/sentinel-entra-connector.png)` |
| **Validation** | KQL query results in Sentinel Logs and/or triggered Incident | `![Sentinel KQL Validation](./images/sentinel-kql-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Connecting **Microsoft Entra ID** telemetry to **Microsoft Sentinel** turns raw sign-in, **Conditional Access**, and **RBAC/PIM** events into actionable threat hunting and incident workflows.
- **Key Takeaway 2:** Validating ingestion with targeted **KQL** queries after configuration changes quickly confirms data flow and helps tune detection rules with less noise.

---

## References

Microsoft Learn references.

- [What is Microsoft Sentinel?](https://learn.microsoft.com/en-us/azure/sentinel/overview)
- [Connect Microsoft Entra ID data to Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/connect-microsoft-entra-id)
- [Tutorial: Use KQL in Azure Monitor and Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/)
