# 🕵️ Lab 07 - Threat Hunting with KQL in Microsoft Sentinel

## 🎯 Discover Hidden Threats Before They Become Incidents

---

# 🌌 Microsoft Sentinel Threat Hunter Edition

### 🎨 Theme Colors

🔵 Microsoft Blue `#0078D4`

🟣 Sentinel Purple `#5C2D91`

🟢 Hunting Success `#107C10`

🟠 Threat Intelligence `#FFB900`

🔴 Active Threat `#D13438`

🌊 KQL Analytics Cyan `#06B6D4`

⚫ Dark SOC Background `#0F172A`

🌌 Investigation Workspace `#1E293B`

---

# 🌟 Welcome to Threat Hunting

Traditional SOC operations rely on:

```text
Alert
↓
Investigation
↓
Response
```

But what happens when attackers avoid detection?

What if:

✅ No alert is triggered

✅ No incident is created

✅ No SOC analyst is notified

This is where **Threat Hunting** becomes essential.

Threat Hunting is a proactive process where security analysts search for hidden Indicators of Compromise (IOCs), suspicious behaviors, and attacker activities before automated detections identify them.

Unlike reactive security operations, Threat Hunting actively seeks evidence of malicious activity that might otherwise remain undetected.

---

## 🎯 Why Threat Hunting Matters

Modern attackers frequently use:

- Legitimate credentials
- Living-off-the-Land techniques
- Native Windows tools
- Cloud-based services
- Slow-moving attack methodologies

These techniques often generate little or no alerting.

Threat Hunting helps organizations:

✅ Discover hidden threats

✅ Identify compromised users

✅ Detect lateral movement

✅ Uncover persistence mechanisms

✅ Reduce attacker dwell time

✅ Strengthen detection engineering

---

## 🏹 The Threat Hunter Mindset

A Threat Hunter asks questions such as:

```text
Are privileged accounts logging in from unusual locations?

Are users accessing systems outside working hours?

Has anyone recently been assigned elevated privileges?

Are PowerShell executions occurring unexpectedly?

Are suspicious IP addresses interacting with corporate resources?
```

Every hunt begins with a hypothesis.

---

## 🎨 Microsoft Sentinel Hunting Workflow

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A["🔍 Hunting Hypothesis"]
--> B["📊 Data Collection"]

B --> C["💻 KQL Analysis"]

C --> D["🕵 Threat Investigation"]

D --> E["📌 Bookmark Evidence"]

E --> F["🚨 Create Incident"]

F --> G["🛡 Threat Response"]
```

# 🚀 Objective

This lab demonstrates how to perform proactive threat hunting using Microsoft Sentinel and KQL.

Upon completion of this lab, you will be able to:

✅ Understand Threat Hunting Methodology

✅ Navigate Hunting Workspace

✅ Execute Built-in Hunting Queries

✅ Create Custom KQL Queries

✅ Investigate Suspicious Users

✅ Identify Threat Indicators

✅ Create Hunting Bookmarks

✅ Convert Findings into Incidents

✅ Correlate Threat Intelligence

✅ Build Advanced Hunting Skills

---

# 💼 Business Requirement

Traditional SIEM detections may not identify:

- Advanced Persistent Threats (APT)
- Insider Threats
- Credential Abuse
- Living-off-the-Land Attacks
- Slow Moving Threats

Organizations require proactive hunting capabilities to identify threats that have bypassed automated defenses.

---

# 🌍 Real World Scenario

Red Team Activity:

An attacker:

✅ Gains access using stolen credentials

✅ Uses legitimate administration tools

✅ Avoids malware execution

✅ Slowly accesses sensitive data

Result:

No traditional detection fires.

Threat Hunting becomes the only way to discover the compromise.

---

# 🏗️ Threat Hunting Architecture

## Hunting Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A["🔍 Hypothesis"]

--> B["📊 Data Collection"]

--> C["💻 KQL Analysis"]

--> D["🕵 Investigation"]

--> E["📌 Bookmark"]

--> F["🚨 Incident"]

--> G["🛡 Response"]
```

---

# 📚 Understanding Each Hunting Component

## 🔍 Hypothesis

Every hunt begins with an assumption.

Example:

```text
What if privileged users are logging into unusual locations?
```

This becomes the hunting hypothesis.

---

## 📊 Data Collection

Available sources include:

✅ Entra ID

✅ Defender for Endpoint

✅ Defender for Identity

✅ Office 365

✅ Azure Activity

✅ Network Security Logs

---

## 💻 KQL Analysis

KQL is the language used to search and analyze data.

Example:

```kql
SigninLogs
| where ResultType == 0
```

Purpose:

Find successful sign-ins.

---

## 🕵 Investigation

Review:

- Accounts
- Devices
- IP Addresses
- Locations
- Time Patterns

---

## 📌 Bookmark

Bookmarks save findings for future investigations.

Think of them as:

```text
Interesting evidence worth tracking
```

---

## 🚨 Incident Creation

Hunting discoveries can be promoted into incidents.

This transitions:

```text
Research
↓
Detection
↓
Response
```

---

# 🌈 Hunting Operations Flow

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart TD

A["🌐 Raw Data"]

--> B["🔎 Hunting Query"]

--> C["📊 Result Analysis"]

--> D["📌 Bookmark"]

--> E["🚨 Incident"]

--> F["👨‍💻 Analyst Investigation"]
```

---

# 🔧 Prerequisites

## Azure Requirements

- Azure Subscription

## Microsoft Sentinel Requirements

- Active Workspace

## Permissions

- Sentinel Contributor
- Security Reader
- Security Operator

## Data Connectors

Recommended:

✅ Entra ID

✅ Defender XDR

✅ Azure Activity

✅ Office 365

---

# 🎨 Understanding Hunting Queries

Microsoft provides built-in hunting queries.

These are based on:

- MITRE ATT&CK
- Threat Intelligence
- Security Research

Benefits:

✅ Fast deployment

✅ Mature detections

✅ Industry best practices

---

# 🚀 Implementation Steps

---

# Step 1 - Open Hunting Workspace

Navigate:

Microsoft Sentinel

→ Threat Hunting

Expected Result:

Hunting Dashboard Opens

---

# Step 2 - Explore Hunting Queries

Observe Categories:

- Credential Access
- Initial Access
- Execution
- Persistence
- Discovery
- Exfiltration

Expected Result:

Built-in hunting queries visible

---

# Step 3 - Execute Built-In Query

Example:

```text
Successful Logins from New Locations
```

Click:

```text
Run Query
```

Expected Result:

Results Generated

---

# Step 4 - Analyze Results

Review:

✅ User

✅ IP Address

✅ Location

✅ Device

✅ Time

Expected Result:

Potential anomalies identified

---

# Step 5 - Create First Custom Hunt

Open:

Logs

Run:

```kql
SigninLogs
| where ResultType == 0
| summarize Count=count()
by UserPrincipalName, Location
| order by Count desc
```

Purpose:

Identify most active users and locations.

---

# Step 6 - Investigate Failed Logins

Run:

```kql
SigninLogs
| where ResultType != 0
| summarize FailedAttempts=count()
by UserPrincipalName
| sort by FailedAttempts desc
```

Purpose:

Detect possible password attacks.

---

# Step 7 - Hunt for Privileged Activity

Run:

```kql
AuditLogs
| where OperationName contains "role"
```

Purpose:

Detect privileged role assignments.

---

# Step 8 - Hunt for New Administrators

Run:

```kql
AuditLogs
| where OperationName contains "Add member to role"
```

Purpose:

Identify potential privilege escalation.

---

# Step 9 - Create Investigation Bookmark

Select Results

Click:

```text
Bookmark
```

Add:

- Description
- Tags
- Notes

Expected Result:

Bookmark Created

---

# Step 10 - Create Incident From Hunt

Select Finding

Click:

```text
Create Investigation
```

Expected Result:

Incident Generated

---

# 🎯 Advanced Hunting Techniques

---

# Technique 1

Impossible Travel Analysis

```kql
SigninLogs
| where RiskLevelAggregated != "none"
```

Purpose:

Detect impossible travel scenarios.

---

# Technique 2

High Risk Users

```kql
IdentityInfo
| where BlastRadius == "High"
```

Purpose:

Identify critical identities.

---

# Technique 3

Suspicious PowerShell

```kql
DeviceProcessEvents
| where ProcessCommandLine contains "powershell"
```

Purpose:

Identify execution activity.

---

# Technique 4

Public IP Investigations

```kql
SigninLogs
| summarize Count=count()
by IPAddress
```

Purpose:

Identify suspicious IP usage.

---

# 🌈 MITRE ATT&CK Hunting Framework

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A["🎣 Initial Access"]

--> B["⚙ Execution"]

--> C["🔑 Credential Access"]

--> D["🌐 Discovery"]

--> E["➡ Lateral Movement"]

--> F["📂 Collection"]

--> G["🚨 Exfiltration"]
```

---

# 🎨 Threat Hunter Investigation Journey

```mermaid
%%{init: {'theme':'dark'}}%%

journey

title Microsoft Sentinel Threat Hunting Journey

section Hypothesis

Create Hunt Theory : 5: Hunter

section Investigation

Execute KQL : 5: Hunter

Review Evidence : 4: Hunter

Validate Findings : 5: Hunter

section Decision

Bookmark Activity : 5: Hunter

Create Incident : 5: Hunter

section Response

Contain Threat : 5: SOC

Close Investigation : 4: SOC
```

---

# 📊 Validation

---

## Validation 1

Built-in Query Executed

Expected:

PASS

---

## Validation 2

Custom Query Executed

Expected:

PASS

---

## Validation 3

Results Returned

Expected:

PASS

---

## Validation 4

Bookmark Created

Expected:

PASS

---

## Validation 5

Investigation Created

Expected:

PASS

---

# 📈 Useful Hunting Queries

## Top Failed Login Users

```kql
SigninLogs
| where ResultType != 0
| summarize Count=count()
by UserPrincipalName
| top 10 by Count
```

---

## Top Countries

```kql
SigninLogs
| summarize Count=count()
by Location
```

---

## Top IP Addresses

```kql
SigninLogs
| summarize Count=count()
by IPAddress
```

---

## Device Logons

```kql
DeviceLogonEvents
| limit 100
```

---

# 🏆 Threat Hunting Best Practices

---

## ✅ Start With A Hypothesis

Never hunt randomly.

Always ask:

```text
What behavior am I trying to find?
```

---

## ✅ Hunt High Value Assets First

Examples:

- Domain Controllers
- Global Admins
- VIP Accounts
- Executive Mailboxes

---

## ✅ Focus On Behavioral Indicators

Instead of:

```text
Known Malware
```

Focus On:

```text
Suspicious Behavior
```

---

## ✅ Use ATT&CK Framework

Align hunts to attacker tactics.

---

## ✅ Convert Successful Hunts Into Detections

Most mature SOCs:

```text
Hunt Once
Detect Forever
```

---

# 🛠️ Troubleshooting

---

## Issue 1

No Results Returned

Cause:

No matching events

Resolution:

Expand search timeframe

---

## Issue 2

Missing Tables

Cause:

Connector Configuration Issue

Resolution:

Verify Data Connectors

---

## Issue 3

Slow Query Execution

Cause:

Large Dataset

Resolution:

Optimize KQL

---

## Issue 4

Bookmark Not Visible

Cause:

Permission Issue

Resolution:

Verify Sentinel Permissions

---

# 📸 Screenshots

---

## Screenshot 1

Hunting Dashboard

```text
/Screenshots/Lab07-01-HuntingDashboard.png
```

---

## Screenshot 2

Built-In Hunting Queries

```text
/Screenshots/Lab07-02-HuntingQueries.png
```

---

## Screenshot 3

Custom KQL Query

```text
/Screenshots/Lab07-03-KQLQuery.png
```

---

## Screenshot 4

Query Results

```text
/Screenshots/Lab07-04-Results.png
```

---

## Screenshot 5

Bookmark Creation

```text
/Screenshots/Lab07-05-Bookmark.png
```

---

## Screenshot 6

Threat Investigation

```text
/Screenshots/Lab07-06-Investigation.png
```

---

# 🏆 Lessons Learned

---

## Key Learning 1

Threat Hunting is proactive security.

---

## Key Learning 2

KQL is the foundation of Sentinel hunting.

---

## Key Learning 3

Bookmarks preserve intelligence.

---

## Key Learning 4

Good hunts become analytics rules.

---

## Key Learning 5

Behavioral analysis often detects advanced threats.

---

## Key Learning 6

MITRE ATT&CK provides excellent hunting guidance.

---

# 📚 Microsoft Learn References

Microsoft Learn includes hunting as a core Sentinel operational capability within security operations training and skill-up guidance. 【1-22173c】【2-437209】

## Microsoft Sentinel Hunting

https://learn.microsoft.com/azure/sentinel/hunting

## KQL Fundamentals

https://learn.microsoft.com/azure/data-explorer/kusto/query/

## SC-200 Learning Path

https://learn.microsoft.com/training/paths/sc-200-create-detections-perform-investigations-azure-sentinel/

## Microsoft Sentinel Documentation

https://learn.microsoft.com/azure/sentinel/

---

# ✅ Lab Completion Checklist

- [ ] Hunting Workspace Opened
- [ ] Built-in Queries Reviewed
- [ ] Custom KQL Created
- [ ] Hunt Executed
- [ ] Results Analyzed
- [ ] Bookmark Created
- [ ] Incident Generated
- [ ] Screenshots Captured
- [ ] Notes Documented
- [ ] Lessons Learned Recorded

---

# 🚀 Next Lab

Lab 08 – Threat Intelligence Integration

Topics Covered:

✅ IOC Management

✅ Threat Intelligence Upload

✅ Microsoft Defender Threat Intelligence

✅ Indicator Matching

✅ IOC Correlation

✅ Threat Feeds

✅ Threat Enrichment

✅ Threat Attribution
