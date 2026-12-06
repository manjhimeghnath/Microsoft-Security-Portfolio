# Lab 02 - Microsoft Sentinel Data Connector Configuration

## Lab Name

Connect Data Sources to Microsoft Sentinel

---

## Objective

This lab demonstrates how to connect data sources to Microsoft Sentinel using built-in Data Connectors.

Upon completion of this lab, you will be able to:

- Understand Microsoft Sentinel data ingestion architecture
- Configure native Microsoft connectors
- Connect Microsoft Entra ID logs
- Connect Microsoft Defender XDR
- Connect Azure Activity Logs
- Validate data ingestion
- Troubleshoot connector issues

---

## Business Requirement

A SIEM solution is only as valuable as the data it receives.

Organizations require visibility into:

- User Authentication
- Endpoint Security
- Email Security
- Cloud Resources
- Network Traffic
- Identity-related Threats

Microsoft Sentinel Data Connectors provide a secure mechanism for collecting telemetry from Microsoft and third-party systems into a centralized monitoring platform.

### Common Customer Scenarios

#### Scenario 1 - Security Monitoring

The organization wants centralized monitoring across:

- Microsoft Entra ID
- Microsoft Defender
- Azure Resources

#### Scenario 2 - Compliance

Security events must be retained and monitored for audit purposes.

#### Scenario 3 - Threat Detection

Security teams require real-time detection of:

- Account Compromise
- Malware
- Privilege Escalation
- Suspicious Sign-ins

---

## Prerequisites

### Azure Requirements

- Azure Subscription
- Microsoft Sentinel Enabled Workspace

### Identity Requirements

- Microsoft Entra ID Tenant

### Permissions

- Global Administrator
- Security Administrator
- Sentinel Contributor

### Existing Resources

- Log Analytics Workspace
- Microsoft Sentinel Workspace

---

## Architecture

### Data Collection Architecture

                            +----------------+
                            |  Entra ID      |
                            +-------+--------+
                                    |
                                    |
                            +-------v--------+
                            | Data Connector |
                            +-------+--------+
                                    |
                                    |
+-------------+           +---------v----------+       +-------------+
| Azure Logs  |---------->| Log Analytics      |<------| Defender XDR|
+-------------+           | Workspace          |       +-------------+
                          +---------+----------+
                                    |
                                    |
                          +---------v----------+
                          | Microsoft Sentinel |
                          +---------+----------+
                                    |
                         +----------+----------+
                         | Analytics Rules     |
                         | Incidents           |
                         | Hunting             |
                         | Workbooks           |
                         +--------------------+

---

## Connector Priority Recommendation

Microsoft recommends onboarding critical security data sources first.

### Tier 1 Connectors

- Microsoft Entra ID
- Microsoft Defender XDR
- Azure Activity
- Microsoft Defender for Endpoint
- Microsoft Defender for Identity
- Microsoft Defender for Office 365

### Tier 2 Connectors

- Office 365
- AWS
- Palo Alto
- Cisco
- Check Point
- CEF/Syslog Sources

### Tier 3 Connectors

- Custom applications
- Custom logs
- API integrations

---

# Implementation Steps

---

## Step 1 - Open Microsoft Sentinel

1. Login to Azure Portal

https://portal.azure.com

2. Search:

Microsoft Sentinel

3. Open:

Sentinel Workspace

Expected Result:

Sentinel Overview Dashboard loads.

---

## Step 2 - Open Data Connectors

1. Navigate to:

Microsoft Sentinel

2. Select:

Content Management

OR

Data Connectors

3. Review available connectors.

Expected Result:

Connector catalog displays supported integrations.

---

## Step 3 - Connect Microsoft Entra ID

### Why This Connector Matters

Provides visibility into:

- User Sign-ins
- Failed Logons
- Risky Users
- Conditional Access Events
- Audit Logs

### Configuration

1. Open:

Microsoft Entra ID Connector

2. Select:

Open Connector Page

3. Enable:

✅ Audit Logs

✅ Sign-In Logs

✅ Non-Interactive Sign-In Logs

✅ Service Principal Logs

✅ Managed Identity Logs

4. Save configuration.

Expected Result:

Connector status = Connected

---

## Step 4 - Connect Azure Activity Logs

### Why This Connector Matters

Captures:

- Resource Creation
- Resource Deletion
- RBAC Changes
- Subscription Events

### Configuration

1. Open:

Azure Activity Connector

2. Select:

Open Connector Page

3. Click:

Launch Azure Policy Assignment Wizard

4. Assign Policy

5. Complete Deployment

Expected Result:

Activity Logs begin ingestion.

---

## Step 5 - Connect Microsoft Defender XDR

### Why This Connector Matters

Provides:

- Endpoint Alerts
- Identity Alerts
- Email Security Alerts
- Cloud Application Alerts

### Configuration

1. Open:

Microsoft Defender XDR Connector

2. Click:

Open Connector Page

3. Select:

Connect Incidents

4. Enable:

✅ Incidents

✅ Alerts

✅ Raw Events (if available)

5. Save Configuration

Expected Result:

Security incidents synchronize with Sentinel.

---

## Step 6 - Connect Microsoft Defender for Endpoint

### Data Types

- Device Alerts
- Malware Detections
- EDR Events
- Device Timeline Data

### Configuration

1. Open Connector

2. Enable Connector

3. Validate Permissions

Expected Result:

Endpoint data visible within Sentinel.

---

## Step 7 - Review Connector Health

Navigate to:

Data Connectors

Review:

- Status
- Last Data Received
- Connector Health

Expected Result:

Status = Connected

---

## Step 8 - Verify Tables

Navigate to:

Logs

Run Query:

```kql
AzureActivity
| limit 10
```

Expected Result:

Azure Activity Records Displayed

---

Run:

```kql
SigninLogs
| limit 10
```

Expected Result:

Entra Sign-In Logs Displayed

---

Run:

```kql
SecurityAlert
| limit 10
```

Expected Result:

Security Alerts Displayed

---

## Validation

### Validation 1

Verify Entra ID Logs

```kql
SigninLogs
| summarize Count=count()
```

Expected Result:

Results returned successfully.

---

### Validation 2

Verify Azure Activity Logs

```kql
AzureActivity
| summarize Count=count()
```

Expected Result:

Results returned.

---

### Validation 3

Verify Security Alerts

```kql
SecurityAlert
| summarize TotalAlerts=count()
```

Expected Result:

Alert count available.

---

### Validation 4

Verify Connector Status

Navigate:

Data Connectors

Confirm:

Status = Connected

---

## Troubleshooting

### Issue 1

Connector Stuck in Connecting State

Possible Causes:

- Missing Permissions
- Incomplete Setup

Resolution:

- Verify RBAC
- Reconfigure Connector

---

### Issue 2

No Data Received

Possible Causes:

- No Recent Events
- Data Latency

Resolution:

- Generate Activity
- Wait for ingestion

---

### Issue 3

Authorization Errors

Possible Causes:

- Global Admin permissions absent

Resolution:

Assign:

- Global Administrator
- Security Administrator

---

### Issue 4

Missing Tables

Possible Causes:

- Connector partially configured

Resolution:

Reconnect Data Source

---

## Screenshots

### Screenshot 1

Sentinel Workspace Homepage

File:

/Screenshots/Lab02-01-SentinelHome.png

---

### Screenshot 2

Data Connector Page

File:

/Screenshots/Lab02-02-Connectors.png

---

### Screenshot 3

Microsoft Entra Connector

File:

/Screenshots/Lab02-03-EntraConnector.png

---

### Screenshot 4

Defender XDR Connector

File:

/Screenshots/Lab02-04-MXDRConnector.png

---

### Screenshot 5

Connector Health Status

File:

/Screenshots/Lab02-05-ConnectorHealth.png

---

### Screenshot 6

KQL Validation Queries

File:

/Screenshots/Lab02-06-KQLValidation.png

---

## Lessons Learned

### Key Learning 1

Microsoft Sentinel relies entirely on data sources.

### Key Learning 2

Poor connector design results in poor detections.

### Key Learning 3

Microsoft security products provide native integration with Sentinel.

### Key Learning 4

Entra ID logs are among the most valuable identity telemetry sources.

### Key Learning 5

Microsoft Defender XDR provides rich endpoint and incident telemetry.

### Key Learning 6

Connector health should be monitored continuously.

---

## Common SOC Use Cases

### Use Case 1

Suspicious Login Detection

Data Source:

Microsoft Entra ID

---

### Use Case 2

Malware Detection

Data Source:

Microsoft Defender for Endpoint

---

### Use Case 3

Privilege Escalation Detection

Data Source:

Azure Activity Logs

---

### Use Case 4

Phishing Investigation

Data Source:

Microsoft Defender for Office 365

---

## Important Microsoft Learn References

### Microsoft Sentinel Documentation

https://learn.microsoft.com/azure/sentinel/

### Data Connectors Reference

https://learn.microsoft.com/azure/sentinel/data-connectors-reference

### Connect Microsoft Defender XDR

https://learn.microsoft.com/azure/sentinel/connect-microsoft-defender-xdr

### Connect Microsoft Entra ID

https://learn.microsoft.com/azure/sentinel/connect-azure-active-directory

### Azure Activity Connector

https://learn.microsoft.com/azure/sentinel/connect-azure-activity

### Microsoft Sentinel Deployment Guide

https://learn.microsoft.com/azure/sentinel/configure-content

---

## Lab Completion Checklist

- [ ] Sentinel Workspace Available
- [ ] Entra ID Connected
- [ ] Azure Activity Connected
- [ ] Microsoft Defender Connected
- [ ] Tables Verified
- [ ] Connector Health Verified
- [ ] Screenshots Captured
- [ ] Documentation Updated
- [ ] Lessons Learned Added

---

## Next Lab

Lab 03 - Analytics Rule Creation and Threat Detection Engineering

This lab will demonstrate how to create custom KQL-based detections, scheduled analytics rules, NRT rules, entity mapping, alert enrichment, and incident generation.
