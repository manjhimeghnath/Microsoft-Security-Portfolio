# Lab 03 - Analytics Rule Creation & Threat Detection Engineering

---

## Lab Name

Threat Detection Using Microsoft Sentinel Analytics Rules

---

## Objective

This lab demonstrates how to create, tune, test, and manage Microsoft Sentinel Analytics Rules for automated threat detection.

By completing this lab, you will learn how to:

- Understand Sentinel Detection Architecture
- Create Scheduled Analytics Rules
- Create Near Real-Time (NRT) Rules
- Configure Entity Mapping
- Configure Alert Enrichment
- Create Incident Generation Logic
- Tune Detection Sensitivity
- Validate Detection Effectiveness
- Follow Detection Engineering Best Practices

---

## Business Requirement

Modern Security Operations Centers (SOCs) must identify threats quickly and accurately.

Without automated detection:

- Malicious activity may go unnoticed
- Security teams become overwhelmed
- Threat dwell time increases
- Compliance requirements may not be met

Analytics Rules transform raw security logs into actionable alerts and incidents.

---

## Real Customer Scenario

A customer wants to detect:

- Multiple failed sign-ins
- Password spray attacks
- Impossible travel events
- Privileged role assignments
- Malware execution
- Suspicious PowerShell activity

Microsoft Sentinel Analytics Rules provide automated detection and response.

---

# Architecture

## High Level Detection Flow

```mermaid
flowchart LR

A[Data Sources] --> B[Log Analytics Workspace]

B --> C[KQL Analytics Rules]

C --> D[Alert Generated]

D --> E[Incident Created]

E --> F[SOC Investigation]

F --> G[Automation Rules]

G --> H[Playbooks]
```

---

## Analytics Rule Architecture

```mermaid
flowchart TD

A[Entra ID Logs]

B[Defender Logs]

C[Azure Activity]

D[Network Logs]

A --> E[KQL Query]

B --> E

C --> E

D --> E

E --> F[Analytics Rule]

F --> G[Entity Mapping]

G --> H[Alert]

H --> I[Incident]

I --> J[Investigation Graph]
```

---

## Detection Engineering Lifecycle

```mermaid
flowchart LR

A[Identify Threat]

--> B[Create KQL Query]

--> C[Test Query]

--> D[Create Analytics Rule]

--> E[Generate Alert]

--> F[Tune Detection]

--> G[Deploy Production Rule]
```

---

## Prerequisites

### Azure Requirements

- Azure Subscription
- Microsoft Sentinel Workspace

### Microsoft Requirements

- Microsoft Entra ID
- Microsoft Defender XDR

### Permissions

- Sentinel Contributor
- Security Administrator
- Log Analytics Contributor

### Data Sources

At least one connector should already be configured:

✅ Entra ID

✅ Defender XDR

✅ Azure Activity

---

# Microsoft Sentinel Analytics Rule Types

---

## Scheduled Analytics Rules

Most common detection type.

Used for:

- Failed Logins
- Brute Force Detection
- Malware Activity
- Privilege Escalation

Execution Frequency:

Every:

- 5 Minutes
- 15 Minutes
- 1 Hour
- Daily

---

## Near Real-Time Rules (NRT)

Provides rapid detection.

Use Cases:

- Ransomware
- Privileged Account Abuse
- Critical Malware Execution

Execution:

Approximately every minute.

---

## Fusion Rules

Microsoft AI-generated detection.

Used for:

- Multi-stage Attacks
- Cross-platform Correlation

---

## Machine Learning Rules

Behavior-based detections.

Examples:

- Impossible Travel
- User Anomalies
- UEBA Events

---

# Implementation Steps

---

# Step 1 - Open Analytics Blade

Navigate:

Microsoft Sentinel

→ Configuration

→ Analytics

Expected Result:

Analytics dashboard appears.

---

# Step 2 - Review Analytics Templates

Select:

Rule Templates

Microsoft provides hundreds of built-in detection templates.

Examples:

- Password Spray
- Impossible Travel
- MFA Bypass
- Malware Activity
- Privilege Escalation

Expected Result:

Template Library visible.

---

# Step 3 - Create Analytics Rule From Template

Choose:

Password Spray Detection

Click:

Create Rule

Expected Result:

Configuration Wizard Opens.

---

# Step 4 - Configure General Settings

Rule Name:

```text
Multiple Failed Logon Attempts
```

Description:

```text
Detects multiple failed authentication attempts
which may indicate brute-force activity.
```

Severity:

```text
Medium
```

MITRE Tactic:

```text
Credential Access
```

Technique:

```text
Brute Force
```

Click:

Next

---

# Step 5 - Configure KQL Query

Sample Query:

```kql
SigninLogs
| where ResultType != 0
| summarize FailedAttempts=count()
by UserPrincipalName, IPAddress
| where FailedAttempts > 5
```

Explanation:

- Review failed logons
- Count attempts
- Identify suspicious IPs

Expected Result:

Results displayed.

---

# Step 6 - Configure Query Scheduling

Run Query Every:

```text
5 Minutes
```

Lookup Data From:

```text
Last 5 Minutes
```

Purpose:

Continuously monitor authentication activity.

---

# Step 7 - Configure Entity Mapping

Entity Mapping improves investigations.

Map:

| Field | Entity |
|---------|----------|
| UserPrincipalName | Account |
| IPAddress | IP Address |

Expected Result:

Investigation graph enrichment enabled.

---

# Step 8 - Configure Alert Details

Custom Alert Name:

```text
Password Spray Attack Detected
```

Custom Alert Description:

```text
User account has experienced multiple
authentication failures from same IP.
```

Severity:

```text
Medium
```

---

# Step 9 - Configure Incident Settings

Enable:

✅ Create Incidents

Grouping:

✅ Group Similar Alerts

Grouping Window:

```text
24 Hours
```

Benefits:

Reduces alert fatigue.

---

# Step 10 - Review And Create

Click:

Review

→ Create

Expected Result:

Analytics Rule becomes active.

---

# Step 11 - Simulate Failed Sign-ins

Generate test failures.

Example:

- Wrong Password
- Locked Account
- Invalid User

Wait:

5-10 Minutes

Expected Result:

Rule triggers.

---

# Step 12 - Review Alerts

Navigate:

Microsoft Sentinel

→ Threat Management

→ Alerts

Verify:

Alert Generated

Expected Result:

Detection Successful.

---

# Step 13 - Review Incident

Navigate:

Incidents

Open Incident

Review:

- Accounts
- IP Addresses
- Alert Timeline

Expected Result:

Investigation Graph Available.

---

# Validation

---

## Validation 1

Run:

```kql
SecurityAlert
| where AlertName contains "Password Spray"
```

Expected Result:

Alert visible.

---

## Validation 2

Verify Incident Creation

Open:

Incidents

Expected Result:

Incident generated automatically.

---

## Validation 3

Review Entity Mapping

Expected:

User Entity appears.

IP Entity appears.

---

## Validation 4

Verify Investigation Graph

Expected:

Connected entities displayed.

---

# Advanced Threat Detection Scenario

---

## Privileged Role Assignment Detection

Query:

```kql
AuditLogs
| where OperationName contains "Add member to role"
```

Purpose:

Detect privilege escalation attempts.

---

## Impossible Travel Detection

Query:

```kql
SigninLogs
| where RiskLevelAggregated != "none"
```

Purpose:

Identify risky authentications.

---

## Azure Resource Deletion Detection

Query:

```kql
AzureActivity
| where OperationNameValue contains "Delete"
```

Purpose:

Detect destructive actions.

---

# Detection Tuning Best Practices

---

## Reduce False Positives

Avoid:

```kql
FailedAttempts > 1
```

Prefer:

```kql
FailedAttempts > 10
```

---

## Exclude Service Accounts

```kql
| where UserPrincipalName !contains "svc"
```

---

## Exclude Trusted IPs

```kql
| where IPAddress !in ("10.10.10.10")
```

---

## Use Watchlists

Reference:

Approved Users

Approved IPs

VIP Accounts

---

# Troubleshooting

---

## Issue 1

Rule Never Triggers

Cause:

No matching events.

Resolution:

Verify KQL query.

---

## Issue 2

No Incidents Created

Cause:

Incident creation disabled.

Resolution:

Enable incident creation.

---

## Issue 3

Entity Mapping Missing

Cause:

Fields improperly mapped.

Resolution:

Configure Account and IP entities.

---

## Issue 4

False Positives

Cause:

Threshold too low.

Resolution:

Tune detection logic.

---

# Screenshots

---

## Screenshot 1

Analytics Workspace

```text
/Screenshots/Lab03-01-AnalyticsDashboard.png
```

---

## Screenshot 2

Analytics Rule Templates

```text
/Screenshots/Lab03-02-RuleTemplates.png
```

---

## Screenshot 3

KQL Query Creation

```text
/Screenshots/Lab03-03-KQLRule.png
```

---

## Screenshot 4

Entity Mapping

```text
/Screenshots/Lab03-04-EntityMapping.png
```

---

## Screenshot 5

Generated Alert

```text
/Screenshots/Lab03-05-AlertGenerated.png
```

---

## Screenshot 6

Incident Investigation

```text
/Screenshots/Lab03-06-IncidentInvestigation.png
```

---

# Lessons Learned

---

## Key Learning 1

Analytics Rules are the heart of Microsoft Sentinel detection.

---

## Key Learning 2

Entity Mapping significantly improves investigations.

---

## Key Learning 3

Proper KQL optimization reduces false positives.

---

## Key Learning 4

Detection tuning is an ongoing process.

---

## Key Learning 5

Alert grouping reduces SOC workload.

---

## Key Learning 6

MITRE ATT&CK mapping improves threat visibility.

---

# Important Microsoft Learn References

## Threat Detection with Analytics

https://learn.microsoft.com/en-us/training/modules/detect-threats-sentinel-analytics/

## Analytics Rules Documentation

https://learn.microsoft.com/azure/sentinel/detect-threats-built-in

## Near Real-Time Analytics Rules

https://learn.microsoft.com/azure/sentinel/near-real-time-rules

## Scheduled Analytics Rules

https://learn.microsoft.com/azure/sentinel/scheduled-rules-overview

## Entity Mapping

https://learn.microsoft.com/azure/sentinel/map-data-fields-to-entities

## Alert Customization

https://learn.microsoft.com/azure/sentinel/customize-alert-details

---

# Lab Completion Checklist

- [ ] Analytics blade explored
- [ ] Templates reviewed
- [ ] Rule created
- [ ] KQL tested
- [ ] Entity mapping configured
- [ ] Alert enrichment completed
- [ ] Incident creation enabled
- [ ] Validation completed
- [ ] Screenshots captured
- [ ] Lessons learned documented

---

# Next Lab

Lab 04 - Security Incident Investigation & Incident Management

Topics:

✅ Incident Queue

✅ Incident Investigation Graph

✅ Evidence Analysis

✅ Entity Correlation

✅ MITRE ATT&CK Investigation

✅ Response Actions

✅ Incident Closure Workflow

✅ SOC Analyst Procedures
