# Lab 02 - Microsoft Sentinel Workspace Deployment

## Lab Name
**Microsoft Sentinel Workspace Deployment**

## Objective
This lab demonstrates how to deploy and configure a Microsoft Sentinel environment from scratch.

Upon completion of this lab, you will be able to:
* Create an Azure Resource Group
* Deploy a Log Analytics Workspace
* Enable Microsoft Sentinel
* Understand Sentinel architecture
* Verify successful deployment

## Business Requirement
Organizations require a centralized Security Information and Event Management (SIEM) platform that can:
* Collect security logs from multiple sources
* Detect cyber threats
* Automate investigations
* Enable centralized security operations

Microsoft Sentinel provides a cloud-native SIEM and SOAR platform that addresses these requirements.

### Use Cases:
* Security Operations Center (SOC)
* Threat monitoring
* Incident response
* Compliance reporting
* Threat hunting

## Prerequisites

### Azure Requirements
* Active Azure Subscription
* Owner or Contributor permissions
* Internet connectivity

### Identity Requirements
* Microsoft Entra ID Tenant
* Global Administrator or Security Administrator role

### Minimum Access Roles
* Microsoft Sentinel Contributor
* Log Analytics Contributor
* Resource Group Contributor

## Architecture

### High-Level Architecture
```text
+----------------------+
|  Microsoft Entra ID  |
+----------+-----------+
           |
           v
+----------+-----------+
|  Azure Subscription  |
+----------+-----------+
           |
           v
+----------+-----------+
|    Resource Group    |
+----------+-----------+
           |
           v
+----------+-----------+
|    Log Analytics     |
|      Workspace       |
+----------+-----------+
           |
           v
+----------+-----------+
|  Microsoft Sentinel  |
+----------+-----------+
           |
    +------+------+
    |             |
    v             v
Data Sources   Investigations
Analytics Rules SOC Operations
```

### Component Description

* **Azure Subscription:** Provides cloud resource management.
* **Resource Group:** Logical container used to organize resources.
* **Log Analytics Workspace:** Stores and analyzes security logs.
* **Microsoft Sentinel:** Provides:
  * SIEM
  * SOAR
  * Threat Intelligence
  * Incident Management
  * Hunting Capabilities

## Implementation Steps

### Step 1 - Login to Azure Portal
1. Open browser.
2. Navigate to: [https://portal.azure.com](https://portal.azure.com)
3. Authenticate using:
   * Work Account
   * Microsoft Entra ID Account

**Expected Result:**
Azure Portal dashboard appears.

### Step 2 - Create Resource Group
1. Search for: **Resource Groups**
2. Click: **Create**
3. Configure:

| Setting | Value |
| :--- | :--- |
| **Subscription** | Azure Subscription |
| **Resource Group Name** | `RG-Sentinel-Lab` |
| **Region** | East US |

4. Click: **Review + Create**
5. Click: **Create**

**Expected Result:**
Resource Group successfully deployed.

### Step 3 - Create Log Analytics Workspace
1. Search: **Log Analytics Workspace**
2. Select: **Create**
3. Configure values:

| Setting | Value |
| :--- | :--- |
| **Subscription** | Azure Subscription |
| **Resource Group** | `RG-Sentinel-Lab` |
| **Workspace Name** | `LAW-Sentinel-Lab` |
| **Region** | East US |

4. Review.
5. Create Workspace.

> **Deployment time:** Approximately 2 minutes.

**Expected Result:**
Workspace status = `Succeeded`

### Step 4 - Open Microsoft Sentinel
1. Search: **Microsoft Sentinel**
2. Select: **Microsoft Sentinel**

**Expected Result:**
Sentinel Landing Page loads.

### Step 5 - Add Workspace to Sentinel
1. Click: **Create Microsoft Sentinel**
2. Select: `LAW-Sentinel-Lab`
3. Click: **Add** *(The deployment process begins.)*

**Expected Result:**
Microsoft Sentinel activates on the workspace.

### Step 6 - Verify Registration
Navigate to: **Microsoft Sentinel**

Confirm:
* Workspace visible
* Status healthy
* Data connectors blade available
* Analytics blade available

**Expected Result:**
Deployment completed successfully.

### Step 7 - Review Sentinel Navigation
Explore the following modules:

* **Data Connectors** — Used to connect:
  * Microsoft Defender
  * Entra ID
  * Azure Activity
  * Office 365
  * Firewall Logs
* **Analytics** — Used for:
  * Detection Rules
  * Alert Generation
* **Incidents** — Used for:
  * Incident Investigation
  * Case Management
* **Hunting** — Used for:
  * Proactive Threat Hunting
* **Workbooks** — Used for:
  * Dashboards
  * Visualization
* **Automation** — Used for:
  * SOAR
  * Logic Apps
  * Automated Response

## Validation
Perform the following checks.

### Validation 1
* **Action:** Navigate to **Microsoft Sentinel**. Confirm Workspace appears.
* **Result:** `PASS`

### Validation 2
* **Action:** Open **Analytics** blade. Confirm Rule Templates visible.
* **Result:** `PASS`

### Validation 3
* **Action:** Open **Data Connectors**. Confirm Connector Catalog visible.
* **Result:** `PASS`

### Validation 4
* **Action:** Open **Workbooks**. Confirm Workbook Templates visible.
* **Result:** `PASS`

## Troubleshooting

### Issue 1: Resource Group Creation Failed
* **Possible Causes:**
  * Subscription disabled
  * Insufficient permissions
* **Resolution:**
  * Verify subscription status
  * Assign Contributor role

### Issue 2: Workspace Deployment Failed
* **Possible Causes:**
  * Quota limits
  * Region restriction
* **Resolution:**
  * Select different region
  * Verify Azure quotas

### Issue 3: Microsoft Sentinel Cannot Be Enabled
* **Possible Causes:**
  * Workspace deployment incomplete
* **Resolution:**
  * Wait until workspace reaches Succeeded state

### Issue 4: Permission Denied
* **Possible Causes:**
  * Insufficient Azure RBAC rights
* **Resolution:** Assign one of:
  * Sentinel Contributor
  * Security Administrator

## Screenshots
Add screenshots for:

### Screenshot 1: Azure Portal Home
![Azure Portal Home](/Screenshots/Lab01-01-AzurePortal.png)
* **Image Location:** `/Screenshots/Lab01-01-AzurePortal.png`

### Screenshot 2: Resource Group Creation
![Resource Group Creation](/Screenshots/Lab01-02-RGCreation.png)
* **Image Location:** `/Screenshots/Lab01-02-RGCreation.png`

### Screenshot 3: Log Analytics Deployment
![Log Analytics Deployment](/Screenshots/Lab01-03-LAWCreation.png)
* **Image Location:** `/Screenshots/Lab01-03-LAWCreation.png`

### Screenshot 4: Microsoft Sentinel Activation
![Microsoft Sentinel Activation](/Screenshots/Lab01-04-SentinelEnable.png)
* **Image Location:** `/Screenshots/Lab01-04-SentinelEnable.png`

### Screenshot 5: Deployment Verification
![Deployment Verification](/Screenshots/Lab01-05-Validation.png)
* **Image Location:** `/Screenshots/Lab01-05-Validation.png`

## Lessons Learned

* **Key Learning 1:** Microsoft Sentinel requires a Log Analytics Workspace.
* **Key Learning 2:** All collected data is stored within the workspace.
* **Key Learning 3:** Sentinel extends the workspace with:
  * SIEM
  * SOAR
  * Threat Detection
  * Hunting Capabilities
* **Key Learning 4:** RBAC permissions play a critical role in deployment.
* **Key Learning 5:** Deployment follows:
  `Azure Subscription → Resource Group → Log Analytics Workspace → Sentinel`

## References

### Microsoft Learn
* Microsoft Sentinel Documentation
* Deploy Microsoft Sentinel
* Log Analytics Workspace Overview
* Sentinel Architecture Guidance

### Official References:
* [https://learn.microsoft.com/azure/sentinel/](https://learn.microsoft.com/azure/sentinel/)
* [https://learn.microsoft.com/azure/sentinel/quickstart-onboard](https://learn.microsoft.com/azure/sentinel/quickstart-onboard)
* [https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview](https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview)

## Lab Completion Checklist
- [ ] Resource Group created
- [ ] Log Analytics Workspace created
- [ ] Sentinel enabled
- [ ] Workspace verified
- [ ] Analytics blade verified
- [ ] Data Connectors reviewed
- [ ] Screenshots captured
- [ ] Lessons learned documented
