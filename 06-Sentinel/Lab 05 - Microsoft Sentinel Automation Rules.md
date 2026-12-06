# Lab 05 - Microsoft Sentinel Automation Rules

---

# 🎯 Lab Name

Automating Incident Management Using Microsoft Sentinel Automation Rules

---

# 🚀 Objective

This lab demonstrates how to create and manage Automation Rules in Microsoft Sentinel.

Upon completion you will be able to:

✅ Understand Automation Rule Architecture

✅ Configure Incident Automation

✅ Enable Dynamic Assignment

✅ Auto-Tag Incidents

✅ Auto-Escalate High Severity Events

✅ Trigger Playbooks

✅ Reduce Alert Fatigue

✅ Improve SOC Efficiency

✅ Implement Automated Response Workflows

---

# 💼 Business Requirement

Large enterprises often face:

- Thousands of alerts per day
- Limited SOC manpower
- Delayed investigations
- Inconsistent triage procedures

Automation Rules help ensure:

- Consistent handling
- Faster response
- Reduced analyst workload
- Improved threat containment

---

# 🌍 Real World Scenario

A phishing incident is generated.

Without Automation:

1. Alert created
2. Incident generated
3. Analyst reviews
4. Analyst tags
5. Analyst assigns
6. Analyst triggers playbook

Time:

15-20 Minutes

With Automation:

1. Incident created
2. Auto-assigned
3. Auto-tagged
4. Playbook triggered

Time:

Less than 30 Seconds

---

# 🏗️ Automation Architecture

## Security Operations Automation Flow

```mermaid
flowchart LR

A[Security Alert]

--> B[Incident Created]

--> C[Automation Rule]

--> D[Tag Incident]

--> E[Assign Owner]

--> F[Run Playbook]

--> G[Notify Teams]

--> H[SOC Investigation]
```

---

## Microsoft Sentinel Automation Engine

```mermaid
flowchart TD

A[Analytics Rule]

--> B[Alert]

--> C[Incident]

--> D[Automation Rules]

D --> E[Severity Update]

D --> F[Tag Assignment]

D --> G[Owner Assignment]

D --> H[Playbook Trigger]

H --> I[Logic App]

I --> J[Automated Response]
```

---

# 🌈 Dark Theme SOC Automation Workflow

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A["🚨 Incident"]

--> B["⚙ Automation Rule"]

--> C["🏷 Add Tags"]

--> D["👤 Assign Analyst"]

--> E["📩 Notify Team"]

--> F["🤖 Launch Playbook"]

--> G["✅ Investigation"]
```

---

# 🔧 Prerequisites

## Azure Requirements

- Azure Subscription

## Microsoft Sentinel

- Sentinel Workspace Enabled

## Required Permissions

- Sentinel Contributor
- Security Administrator

## Existing Components

✅ Analytics Rule

✅ Incident Generation

✅ Log Analytics Workspace

---

# 📚 Understanding Automation Rules

Automation Rules are designed to:

- Manage Incidents
- Perform Triage
- Trigger Actions
- Execute Playbooks

They operate automatically based on conditions.

---

# 🏷 Common Automation Actions

| Action | Purpose |
|----------|----------|
| Change Severity | Risk Classification |
| Assign Owner | Analyst Assignment |
| Add Tags | Categorization |
| Close Incident | False Positive Handling |
| Run Playbook | SOAR Automation |
| Update Status | Workflow Management |

---

# 🚀 Implementation Steps

---

# Step 1 - Open Automation Rules

Navigate:

Microsoft Sentinel

→ Automation

→ Automation Rules

Expected Result:

Automation Rule dashboard opens.

---

# Step 2 - Create New Automation Rule

Click:

```text
Create
```

Select:

```text
Automation Rule
```

Expected Result:

Configuration wizard appears.

---

# Step 3 - Configure Basic Settings

Rule Name:

```text
Critical Incident Auto Escalation
```

Description:

```text
Automatically escalates critical incidents.
```

Order:

```text
100
```

Status:

```text
Enabled
```

---

# Step 4 - Define Trigger

Trigger Type:

```text
When Incident Is Created
```

Expected Result:

Automation executes upon incident creation.

---

# Step 5 - Configure Conditions

Condition:

```text
Severity = High
```

OR

```text
Severity = Critical
```

Optional Condition:

```text
Title Contains Malware
```

Expected Result:

Automation only targets qualifying incidents.

---

# Step 6 - Configure Actions

Action 1:

```text
Assign Owner
```

Value:

```text
SOC Tier 2 Team
```

---

Action 2:

```text
Add Tag
```

Tag:

```text
CriticalThreat
```

---

Action 3:

```text
Change Priority
```

Priority:

```text
High
```

---

# Step 7 - Save Rule

Click:

```text
Apply
```

Expected Result:

Rule appears in dashboard.

---

# Step 8 - Generate Test Incident

Trigger:

- Analytics Rule
- Password Spray Detection
- Malware Detection

Expected Result:

Incident generated.

---

# Step 9 - Verify Automation Execution

Navigate:

Incidents

Review:

✅ Owner Assigned

✅ Tag Added

✅ Priority Updated

Expected Result:

Automation actions executed.

---

# Step 10 - Review Execution Log

Open:

Automation Rule

Review:

Run History

Expected Result:

Successful execution recorded.

---

# 🔥 Advanced Automation Scenario

---

## Scenario 1

Auto-Close Test Alerts

Condition:

```text
Tag = LAB
```

Action:

```text
Close Incident
```

Reason:

```text
False Positive
```

---

## Scenario 2

Ransomware Detection

Condition:

```text
Title Contains Ransomware
```

Action:

```text
Run Playbook
```

Result:

Device Isolation

---

## Scenario 3

VIP User Monitoring

Condition:

```text
Tag = VIP
```

Action:

```text
Notify Security Team
```

---

# 🎨 SOC Incident Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%

stateDiagram-v2

[*] --> Alert

Alert --> Incident

Incident --> AutoTagging

AutoTagging --> Assignment

Assignment --> PlaybookExecution

PlaybookExecution --> Investigation

Investigation --> Remediation

Remediation --> Closure

Closure --> [*]
```

---

# ✅ Validation

---

## Validation 1

Automation Rule Created

Expected:

PASS

---

## Validation 2

Incident Triggered

Expected:

PASS

---

## Validation 3

Tag Automatically Added

Expected:

PASS

---

## Validation 4

Owner Assigned

Expected:

PASS

---

## Validation 5

Playbook Executed

Expected:

PASS

---

# 📊 Automation Health Dashboard Query

```kql
SecurityIncident
| summarize Count=count() by Status
```

---

# 📊 Incident By Severity

```kql
SecurityIncident
| summarize Count=count() by Severity
```

---

# 📊 Recently Automated Incidents

```kql
SecurityIncident
| where TimeGenerated > ago(24h)
| project Title, Severity, Owner
```

---

# 🎯 Automation Best Practices

---

## ✅ Use Naming Standards

Example:

```text
AUTO-Critical-Escalation
```

---

## ✅ Minimize Complexity

Build multiple simple rules.

Avoid one giant rule.

---

## ✅ Prioritize Critical Incidents

Focus on:

- Ransomware
- Privilege Escalation
- Identity Compromise

---

## ✅ Use Tags

Examples:

```text
Critical
Identity
VIP
Malware
Phishing
```

---

## ✅ Integrate Playbooks

Automation Rules become significantly more powerful when connected to Logic Apps.

---

# 🎭 Troubleshooting

---

## Issue 1

Automation Did Not Run

Possible Causes:

- Wrong Conditions
- Rule Disabled

Resolution:

Review Trigger Logic

---

## Issue 2

Owner Not Assigned

Cause:

Invalid User Mapping

Resolution:

Verify Assignment Settings

---

## Issue 3

Playbook Not Triggered

Cause:

Missing Permissions

Resolution:

Verify Logic App Permissions

---

## Issue 4

Multiple Rules Conflict

Cause:

Incorrect Rule Order

Resolution:

Review Processing Order

---

# 📸 Screenshots

---

## Screenshot 1

Automation Dashboard

```text
/Screenshots/Lab05-01-AutomationDashboard.png
```

---

## Screenshot 2

Rule Creation

```text
/Screenshots/Lab05-02-RuleCreation.png
```

---

## Screenshot 3

Condition Configuration

```text
/Screenshots/Lab05-03-Conditions.png
```

---

## Screenshot 4

Action Configuration

```text
/Screenshots/Lab05-04-Actions.png
```

---

## Screenshot 5

Execution History

```text
/Screenshots/Lab05-05-ExecutionHistory.png
```

---

## Screenshot 6

Automated Incident

```text
/Screenshots/Lab05-06-AutomatedIncident.png
```

---

# 🏆 Lessons Learned

---

## Key Learning 1

Automation Rules reduce analyst workload significantly.

---

## Key Learning 2

Consistent incident handling improves SOC effectiveness.

---

## Key Learning 3

Automation Rules execute before analysts become involved.

---

## Key Learning 4

Playbooks provide the next level of automation.

---

## Key Learning 5

Rule ordering is critical for correct execution.

---

## Key Learning 6

Well-designed automation directly reduces MTTR.

---

# 📚 Microsoft Learn References

## Automation Rules

https://learn.microsoft.com/azure/sentinel/automate-incident-handling-with-automation-rules

## Microsoft Sentinel Automation

https://learn.microsoft.com/training/modules/implement-automation-rules-playbooks-sentinel/

## Incident Automation

https://learn.microsoft.com/azure/sentinel/tutorial-respond-threats-playbook

## Microsoft Sentinel Documentation

https://learn.microsoft.com/azure/sentinel/

---

# ✅ Lab Completion Checklist

- [ ] Automation Rules Reviewed
- [ ] New Rule Created
- [ ] Conditions Configured
- [ ] Actions Configured
- [ ] Rule Tested
- [ ] Incident Validated
- [ ] Documentation Updated
- [ ] Screenshots Captured
- [ ] Lessons Learned Recorded

---

# 🚀 Next Lab

Lab 06 - Microsoft Sentinel Playbooks & SOAR

Topics Covered:

✅ Logic Apps Integration

✅ Playbook Architecture

✅ Automated User Blocking

✅ Endpoint Isolation

✅ Teams Notifications

✅ Email Notifications

✅ Threat Containment

✅ Full SOAR Workflows
---
# 1 Mermaid File 1 - Automation Architecture (Automation-Architecture
```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A["🚨 Security Alert"]

--> B["📂 Incident"]

--> C["⚙ Automation Rule"]

--> D["🏷 Add Tag"]

--> E["👤 Assign Owner"]

--> F["🤖 Trigger Playbook"]

--> G["✅ Investigation"]
```
# Mermaid File 2 - SOC Automation Pipeline (SOC-Automation-Pipeline
```mermaid
%%{init: {'theme':'dark'}}%%

flowchart TD

A["🔍 Analytics Rule"]

--> B["🚨 Alert"]

--> C["📁 Incident"]

--> D["⚙ Automation Rule"]

D --> E["📧 Notify"]

D --> F["🏷 Categorize"]

D --> G["👤 Assign"]

D --> H["🤖 Execute SOAR"]

H --> I["🛡 Response Action"]
```
# Mermaid File 3 - Beautiful Dark SOC Journey (SOC-Analyst-Journey
```mermaid
%%{init: {'theme':'dark'}}%%

journey

title Security Operations Automation Journey

section Detection

Alert Created : 5: Sentinel

Incident Generated : 5: Sentinel

section Automation

Tag Applied : 5: Automation

Owner Assigned : 5: Automation

Playbook Triggered : 5: Automation

section Response

Investigation Starts : 5: Analyst

Threat Confirmed : 4: Analyst

Containment Executed : 5: Analyst

section Closure

Resolution : 5: Analyst

Incident Closed : 5: Analyst
```

