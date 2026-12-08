# 🔮 Lab 08 – Microsoft Sentinel Threat Intelligence & IOC Correlation
## 🌍 Transform Global Cyber Intelligence into Real-Time Security Detection

> *"The best SOCs don't just react to attacks. They recognize the attackers before the attack begins."*

---

# 🎨 Microsoft Sentinel Threat Intelligence Premium Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Security Platform |
| 🟣 Intelligence Purple | #5C2D91 | Threat Intelligence |
| 🟢 Trust Green | #107C10 | Verified Indicators |
| 🟠 Feed Orange | #FFB900 | External Threat Feeds |
| 🔴 Threat Red | #D13438 | Active Threats |
| 🌊 Correlation Cyan | #06B6D4 | IOC Correlation |
| ⚫ Dark SOC Background | #0F172A | SOC Theme |
| 🌌 Workspace Panel | #1E293B | Investigation Workspace |

---

```text
╔══════════════════════════════════════════════════════╗
║          MICROSOFT SENTINEL THREAT INTELLIGENCE     ║
║                                                      ║
║   Global Intelligence → Correlation → Detection     ║
║                                                      ║
║      Know The Attacker Before The Attack            ║
╚══════════════════════════════════════════════════════╝
```

---

# 🌟 Welcome to Cyber Threat Intelligence

Traditional SOC operations rely on the following approach:

```text
Attack
↓
Alert
↓
Investigation
↓
Response
```

The problem?

By the time the alert appears:

❌ Attackers may already be inside

❌ Data may already be stolen

❌ Privileged accounts may already be compromised

❌ Lateral movement may already have occurred

---

# 🧠 Intelligence-Driven Security

Modern organizations use Threat Intelligence to identify:

✅ Malicious IP Addresses

✅ Phishing Domains

✅ Malware Hashes

✅ Command and Control Servers

✅ Threat Actor Infrastructure

✅ Active Cyber Campaigns

Before attackers successfully compromise systems.

---

## Intelligence Driven Security Model

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A["🌍 Threat Intelligence"]

--> B["🧠 Correlation"]

--> C["🚨 Detection"]

--> D["📂 Investigation"]

--> E["🛡 Response"]

--> F["✅ Protection"]
```

---

# 🎯 Lab Name

Threat Intelligence Integration and Indicator Correlation using Microsoft Sentinel

---

# 🚀 Objective

This lab demonstrates how to ingest, manage, correlate, investigate, and operationalize Threat Intelligence within Microsoft Sentinel.

Upon completion of this lab, you will be able to:

✅ Understand Cyber Threat Intelligence (CTI)

✅ Understand IOC Management

✅ Configure Threat Intelligence Connectors

✅ Create Threat Indicators

✅ Use Microsoft Defender Threat Intelligence

✅ Enable IOC Correlation

✅ Investigate Threat Matches

✅ Enrich Security Incidents

✅ Create Intelligence-Driven Hunting Queries

✅ Improve Threat Detection Capabilities

---

# 💼 Business Requirement

Modern cyber threats evolve rapidly.

Security teams require:

✅ Early Threat Visibility

✅ Threat Attribution

✅ Threat Feed Integration

✅ Automated IOC Correlation

✅ Threat Hunting Enrichment

✅ Faster Detection

Without Threat Intelligence:

```text
Unknown Threats Remain Unknown
```

With Threat Intelligence:

```text
Unknown Threats Become Detectable
```

---

# 🌍 Real World Scenario

Microsoft and external intelligence portals identify:

```text
IP Address:
185.220.101.45

Domain:
evil-admin-login.com

File Hash:
A8D7E6F3C1A9B4D2

Threat:
Ransomware Command & Control
```

Question:

Did any user, device or workload interact with these indicators?

Microsoft Sentinel answers this question automatically.

---

# 🏗️ Microsoft Sentinel Threat Intelligence Architecture

```mermaid
%%{init: {'theme':'dark','themeVariables':{
'primaryColor':'#5C2D91',
'primaryTextColor':'#FFFFFF',
'primaryBorderColor':'#06B6D4',
'lineColor':'#FFB900',
'secondaryColor':'#1E293B'
}}}%%

flowchart LR

A["🌍 Global Threat Feeds"]

--> B["🧠 Threat Intelligence Platform"]

--> C["📡 Microsoft Sentinel"]

--> D["⚖ IOC Correlation Engine"]

--> E["🚨 Security Alert"]

--> F["📂 Security Incident"]

--> G["🔍 Investigation"]

--> H["🛡 Response"]
```

---

# 📖 Understanding Each Component

---

## 🌍 Global Threat Feeds

Threat feeds provide information about known malicious infrastructure.

Examples:

- Microsoft Defender Threat Intelligence
- MISP
- TAXII
- Open Source Intelligence
- Commercial Threat Providers

### Purpose

Think of threat feeds as:

```text
Global Cyber Radar
```

They help identify threats long before they arrive within your environment.

---

## 🧠 Threat Intelligence Platform

This is the intelligence repository.

Stores:

✅ Domains

✅ URLs

✅ IP Addresses

✅ File Hashes

✅ Email Indicators

✅ Threat Actor Information

### Why Important?

Without a repository:

```text
Threat Data = Noise
```

With a repository:

```text
Threat Data = Actionable Intelligence
```

---

## 📡 Microsoft Sentinel

Consumes intelligence and continuously compares it against:

- Entra ID Logs
- Defender Logs
- Azure Logs
- Endpoint Logs
- Network Logs

Purpose:

Transform intelligence into detection.

---

## ⚖ IOC Correlation Engine

This is the heart of Threat Intelligence operations.

It continuously asks:

```text
Did a malicious IP appear?

Did a malicious domain get accessed?

Did a malicious file execute?
```

If the answer is YES:

```text
Alert
↓
Incident
↓
Investigation
```

---

## 🚨 Security Alert

Generated whenever Sentinel identifies:

✅ IOC Matches

✅ Threat Feed Matches

✅ Malicious Infrastructure Activity

Benefits:

- Early Detection
- Reduced Manual Effort
- Faster Awareness

---

## 📂 Security Incident

Multiple IOC matches may be combined together.

Benefits:

✅ Better Analyst Visibility

✅ Reduced Alert Fatigue

✅ Faster Triaging

✅ Threat Context

---

# 🎨 Threat Intelligence Lifecycle

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart TD

A["📥 Threat Feed Import"]

--> B["🧠 Intelligence Repository"]

--> C["📡 Telemetry Collection"]

--> D["⚖ IOC Correlation"]

--> E["🚨 Threat Match"]

--> F["📂 Security Incident"]

--> G["🔍 Investigation"]

--> H["🛡 Response"]

--> I["✅ Threat Neutralized"]
```

---

# 🔥 Understanding Indicators Of Compromise (IOC)

## What Is An IOC?

An IOC is evidence that may indicate malicious activity.

Examples include:

---

### 🌍 Malicious IP Address

Example:

```text
185.220.101.45
```

May represent:

- Ransomware Node
- Botnet Server
- C2 Infrastructure

---

### 🌐 Malicious Domain

Example:

```text
evil-admin-login.com
```

May indicate:

- Credential Theft
- Phishing Infrastructure

---

### 🔗 Suspicious URL

Example:

```text
hxxps://evil-download.com/update
```

May indicate:

- Malware Download
- Exploit Delivery

---

### 📁 File Hash

Example:

```text
SHA256
```

Used to identify:

- Malware
- Trojans
- Backdoors

---

### 📧 Email Indicator

Example:

```text
attacker@evil.org
```

May indicate:

- Phishing
- Business Email Compromise

---

# 🏛 Threat Intelligence Pyramid

```mermaid
%%{init: {'theme':'dark'}}%%

pyramid-beta

    "🎯 Strategic Intelligence" : 10
    "⚔ Operational Intelligence" : 25
    "🛡 Tactical Intelligence" : 45
    "🔧 Technical Intelligence" : 70
```

---

## 🎯 Strategic Intelligence

Answers:

```text
Who is attacking us?
Why?
```

Audience:

- CISO
- Security Leadership

---

## ⚔ Operational Intelligence

Answers:

```text
What attack campaign are we seeing?
```

Audience:

- Threat Hunting Teams

---

## 🛡 Tactical Intelligence

Answers:

```text
Which ATT&CK techniques are being used?
```

Audience:

- Security Analysts

---

## 🔧 Technical Intelligence

Answers:

```text
Which IP?
Which Domain?
Which Hash?
```

Audience:

- Detection Engineers
- SOC Teams

---

# 🚀 Implementation Steps

---

## Step 1 - Open Threat Intelligence Workspace

Navigate:

```text
Microsoft Sentinel
↓
Threat Management
↓
Threat Intelligence
```

Expected Result:

Threat Intelligence dashboard appears.

---

## Step 2 - Review Existing Indicators

Review:

✅ Indicator Type

✅ Confidence Score

✅ Source

✅ Expiration Date

✅ Threat Type

---

## Step 3 - Create New Indicator

Click:

```text
+ New
```

Example:

```text
Type:
IP Address

Value:
185.220.101.45

Threat Type:
Command and Control

Confidence:
90
```

Save.

Expected Result:

Indicator appears in repository.

---

## Step 4 - Connect Threat Intelligence Feed

Examples:

✅ TAXII

✅ MISP

✅ Microsoft Defender Threat Intelligence

Expected Result:

Intelligence feed begins synchronization.

---

## Step 5 - Enable Intelligence Analytics Rules

Navigate:

```text
Analytics
```

Enable:

✅ TI Map IP Entity

✅ TI Map Domain Entity

✅ TI Map URL Entity

---

## Why These Rules Matter

Without them:

```text
Indicators Exist
But Detection Doesn't
```

With them:

```text
IOC Match
↓
Alert
↓
Incident
```

---

## Step 6 - Generate Security Activity

Examples:

✅ Sign-In Logs

✅ Endpoint Activity

✅ DNS Queries

✅ Firewall Logs

Expected Result:

Correlation engine has activity to analyze.

---

## Step 7 - Review Threat Matches

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A["🌍 Threat Indicator"]

--> B["⚖ Correlation Rule"]

--> C["📡 Security Logs"]

--> D["🚨 Match Found"]

--> E["📂 Incident Created"]
```

Expected Result:

Threat match visible.

---

## Step 8 - Investigate Threat Context

Review:

✅ Threat Actor

✅ Campaign

✅ Reputation

✅ Confidence

✅ Related Infrastructure

Expected Result:

Full contextual intelligence available.

---

# 🕵️ Intelligence Investigation Journey

```mermaid
%%{init: {'theme':'dark'}}%%

journey

title Threat Intelligence Investigation

section Discovery

Threat Feed Imported : 5: Sentinel

Indicator Created : 5: Analyst

section Detection

IOC Match Found : 5: Sentinel

Alert Generated : 5: Sentinel

section Investigation

Analyze User : 5: Analyst

Analyze Device : 5: Analyst

Analyze Timeline : 5: Analyst

section Response

Contain Threat : 5: SOC

Close Incident : 5: SOC
```

---

# 🔍 Intelligence Driven Threat Hunting

## Hunt Active Indicators

```kql
ThreatIntelligenceIndicator
| where Active == true
```

---

## High Confidence Indicators

```kql
ThreatIntelligenceIndicator
| where ConfidenceScore > 80
```

---

## Malicious Domains

```kql
ThreatIntelligenceIndicator
| where DomainName != ""
```

---

## Indicator Categories

```kql
ThreatIntelligenceIndicator
| summarize count() by IndicatorType
```

---

## Threat Intelligence Alerts

```kql
SecurityAlert
| where AlertName contains "Threat"
```

---

# 🌌 Intelligence-To-Protection Workflow

```mermaid
%%{init: {'theme':'dark','themeVariables':{
'primaryColor':'#5C2D91',
'lineColor':'#06B6D4',
'primaryTextColor':'#FFFFFF'
}}}%%

flowchart LR

A["🌍 Global Intelligence"]

--> B["🧠 Sentinel Intelligence"]

--> C["⚖ IOC Correlation"]

--> D["🚨 Threat Detection"]

--> E["📂 Investigation"]

--> F["🛡 Incident Response"]

--> G["✅ Protected Organization"]
```

---

# ✅ Validation

| Validation Item | Result |
|-----------|--------|
| IOC Created | PASS |
| Feed Connected | PASS |
| Analytics Enabled | PASS |
| Threat Match Generated | PASS |
| Incident Created | PASS |

---

# 🏆 Threat Intelligence Best Practices

✅ Use High Confidence Indicators

✅ Remove Expired Indicators

✅ Review Indicator Sources

✅ Correlate Multiple Feeds

✅ Use Intelligence During Hunting

✅ Convert Intelligence Into Detections

✅ Continuously Refine Intelligence Sources

---

# 🛠 Troubleshooting

## Issue

No IOC Match Found

**Cause**

No related activity exists.

**Resolution**

Generate test activity.

---

## Issue

Feed Not Updating

**Cause**

Connector failures.

**Resolution**

Reconnect and validate feed.

---

## Issue

Analytics Rule Not Triggering

**Cause**

Rule disabled.

**Resolution**

Enable TI Analytics Rules.

---

# 📸 Screenshots

```text
Lab08-01-ThreatIntelligenceDashboard.png
Lab08-02-IOC-Creation.png
Lab08-03-ThreatFeedConnector.png
Lab08-04-AnalyticsRules.png
Lab08-05-ThreatMatch.png
Lab08-06-IncidentInvestigation.png
```

---

# 🎓 Lessons Learned

✅ Threat Intelligence provides global attacker awareness

✅ IOC Correlation improves detection speed

✅ Threat context makes investigations faster

✅ Sentinel automates intelligence matching

✅ Threat Hunting becomes more powerful with CTI

✅ Effective intelligence reduces attacker dwell time

---

# 📚 Microsoft Learn References

- https://learn.microsoft.com/azure/sentinel/threat-intelligence
- https://learn.microsoft.com/azure/sentinel/work-with-threat-indicators
- https://learn.microsoft.com/defender/threat-intelligence/

---

# ✅ Lab Completion Checklist

- [ ] Threat Intelligence Workspace Reviewed
- [ ] IOC Created
- [ ] Threat Feed Connected
- [ ] Analytics Rules Enabled
- [ ] IOC Match Verified
- [ ] Incident Investigated
- [ ] Screenshots Added
- [ ] Documentation Updated
- [ ] Lessons Learned Added

---

# 🚀 Next Lab

## Lab 09 - Watchlists & Context Enrichment

Topics:

✅ VIP User Lists

✅ Asset Watchlists

✅ Approved IP Lists

✅ IOC Watchlists

✅ KQL Integration

✅ Threat Enrichment

✅ Advanced Correlation

✅ Detection Enhancement
