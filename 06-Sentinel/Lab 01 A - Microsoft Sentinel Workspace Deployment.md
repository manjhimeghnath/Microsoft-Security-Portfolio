# 🚀 Lab 01 A – Microsoft Sentinel Workspace Deployment
## 🛡 Building the Foundation of a Modern Cloud-Native Security Operations Center

> *"Before we can detect attackers, investigate incidents, hunt threats, or automate responses, we must first build the security platform that powers them all."*

---

# 📋 Executive Summary

This lab establishes the foundational Microsoft Sentinel environment that will be used throughout all subsequent Sentinel exercises.

In this lab, you will deploy a Log Analytics Workspace, onboard Microsoft Sentinel, understand the architecture, validate the deployment, and prepare the environment for detection engineering, threat hunting, incident response, and SOAR automation.

### 🎯 Business Outcomes

✅ Centralized Security Monitoring

✅ Cloud-Native SIEM Platform

✅ Scalable Security Analytics

✅ Unified Security Visibility

✅ Foundation for Detection and Response

✅ SOC Readiness

---

# 🎨 Microsoft Sentinel Foundation Theme

| Element | Color | Purpose |
|----------|----------|----------|
| 🔵 Microsoft Blue | #0078D4 | Microsoft Security Platform |
| 🟣 Sentinel Purple | #5C2D91 | SIEM Platform |
| 🟢 Success Green | #107C10 | Successful Deployment |
| 🟠 Monitoring Orange | #FFB900 | Data Collection |
| 🔴 Threat Detection Red | #D13438 | Security Analytics |
| 🌊 Analytics Cyan | #06B6D4 | Query & Intelligence |
| ⚫ Dark SOC Background | #0F172A | SOC Theme |
| 🌌 Workspace Panel | #1E293B | Investigation Workspace |

---

```text
╔════════════════════════════════════════════════════════════════════╗
║                    MICROSOFT SENTINEL FOUNDATION                 ║
║                                                                    ║
║      Deploy → Connect → Monitor → Detect → Respond                ║
║                                                                    ║
║         Building The Core Of Security Operations                   ║
╚════════════════════════════════════════════════════════════════════╝
```

---

# 🌟 Welcome to Microsoft Sentinel

Every Security Operations Center (SOC) needs a central platform capable of collecting, analyzing, correlating, and investigating massive volumes of security data.

Microsoft Sentinel provides a cloud-native:

✅ SIEM (Security Information and Event Management)

✅ SOAR (Security Orchestration, Automation and Response)

✅ Threat Hunting Platform

✅ Security Analytics Platform

✅ Incident Management System

Think of Sentinel as:

```text
The Central Nervous System
Of Your Security Operations Center
```

---

# 🌍 Real World Business Scenario

A multinational company currently uses:

- Microsoft Entra ID
- Microsoft Defender
- Microsoft 365
- Azure Resources
- Firewalls
- VPN Solutions

Security logs are dispersed across multiple systems.

The security team faces:

❌ Limited visibility

❌ Slow investigations

❌ Manual correlation

❌ Alert overload

❌ Difficult compliance reporting

To solve these challenges, the organization deploys Microsoft Sentinel as a centralized cloud security operations platform.

---

# 🏗 Microsoft Sentinel Architecture

```mermaid
%%{init: {'theme':'dark','themeVariables':{
'primaryColor':'#5C2D91',
'primaryTextColor':'#FFFFFF',
'primaryBorderColor':'#06B6D4',
'lineColor':'#FFB900'
}}}%%

flowchart LR

A["🌍 Security Data Sources"]

--> B["📡 Data Connectors"]

--> C["📊 Log Analytics Workspace"]

--> D["🛡 Microsoft Sentinel"]

--> E["🚨 Analytics"]

--> F["📂 Incidents"]

--> G["⚡ Automation"]
```

---

# 📖 Understanding The Architecture

---

## 🌍 Security Data Sources

Data sources generate security telemetry.

Examples:

✅ Microsoft Entra ID

✅ Microsoft Defender

✅ Azure Activity Logs

✅ Microsoft 365

✅ Firewalls

✅ Servers

✅ Applications

### Purpose

Generate security and operational events.

---

## 📡 Data Connectors

Data Connectors act as secure collection mechanisms.

Think of them as:

```text
Smart Pipelines
That Transport Security Data
```

Examples:

- Entra ID Connector
- Defender Connector
- Office 365 Connector
- Azure Activity Connector

---

## 📊 Log Analytics Workspace

The Log Analytics Workspace is the storage and analytics engine behind Sentinel.

Functions:

✅ Store Logs

✅ Execute KQL Queries

✅ Power Analytics Rules

✅ Support Hunting Activities

✅ Maintain Historical Data

### Why Important?

Without a Log Analytics Workspace:

```text
Microsoft Sentinel Cannot Function
```

---

## 🛡 Microsoft Sentinel

The Sentinel layer provides:

✅ Threat Detection

✅ Hunting

✅ Investigation

✅ Correlation

✅ Response

✅ Intelligence

✅ Automation

Think of Sentinel as:

```text
The Brain Of Security Operations
```

---

## 🚨 Analytics Engine

Processes incoming logs.

Purpose:

Identify:

- Threats
- Malware
- Credential Attacks
- Anomalous Behavior
- Privilege Escalation

---

## 📂 Incident Management

Multiple alerts are grouped into incidents.

Benefits:

✅ Better Visibility

✅ Contextual Investigations

✅ Reduced Alert Fatigue

✅ Faster Analysis

---

## ⚡ Automation

Using:

- Automation Rules
- Playbooks
- Logic Apps

Sentinel can:

✅ Notify Teams

✅ Create Tickets

✅ Isolate Devices

✅ Disable Accounts

---

# 🎨 Sentinel Deployment Journey

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart TD

A["🏗 Create Resource Group"]

--> B["📊 Create Log Analytics Workspace"]

--> C["🛡 Enable Sentinel"]

--> D["📡 Connect Data Sources"]

--> E["📥 Collect Logs"]

--> F["🚨 Detections"]

--> G["⚡ Automation"]
```

---

# 🎯 Lab Name

Microsoft Sentinel Workspace Deployment

---

# 🚀 Lab Objective

This lab demonstrates how to deploy and configure Microsoft Sentinel from scratch within Azure.

At the end of this lab, you will be able to:

✅ Create Resource Groups

✅ Create Log Analytics Workspaces

✅ Enable Microsoft Sentinel

✅ Understand Sentinel Architecture

✅ Verify Deployment Health

✅ Prepare Environment For SOC Operations

---

# 💼 Business Requirement

Organizations require:

✅ Centralized Monitoring

✅ Security Visibility

✅ Threat Detection

✅ Incident Management

✅ Regulatory Compliance

Microsoft Sentinel addresses these requirements through a cloud-native SIEM/SOAR architecture.

---

# 🔧 Prerequisites

## Azure Requirements

- Azure Subscription

## Identity Requirements

- Microsoft Entra ID Tenant

## Access Requirements

- Global Administrator
- Security Administrator
- Owner or Contributor

## Skills

Basic knowledge of:

- Azure Portal
- Microsoft Security Concepts

---

# 🚀 Implementation Steps

---

# Step 1 – Login To Azure Portal

Navigate:

```text
https://portal.azure.com
```

Login with:

- Work Account
- Microsoft Entra ID Account

Expected Result:

Azure Dashboard Opens.

---

# Step 2 – Create Resource Group

Search:

```text
Resource Groups
```

Select:

```text
Create
```

Configure:

```text
Resource Group Name:
RG-Sentinel-Lab

Region:
East US
```

Click:

```text
Review + Create
```

Expected Result:

Resource Group Successfully Created.

---

# Step 3 – Create Log Analytics Workspace

Search:

```text
Log Analytics Workspace
```

Click:

```text
Create
```

Configure:

```text
Workspace Name:
LAW-Sentinel-Lab
```

Associate:

```text
RG-Sentinel-Lab
```

Click:

```text
Review + Create
```

Expected Result:

Log Analytics Workspace Created.

---

# Step 4 – Open Microsoft Sentinel

Search:

```text
Microsoft Sentinel
```

Open:

```text
Microsoft Sentinel
```

Expected Result:

Sentinel Landing Page Opens.

---

# Step 5 – Enable Microsoft Sentinel

Click:

```text
Create Microsoft Sentinel
```

Select:

```text
LAW-Sentinel-Lab
```

Click:

```text
Add
```

Expected Result:

Sentinel Enabled Successfully.

---

# Step 6 – Validate Deployment

Review:

✅ Workspace

✅ Analytics

✅ Automation

✅ Hunting

✅ Incidents

Expected Result:

Sentinel Dashboard Available.

---

# 🎨 Sentinel Portal Overview

```mermaid
%%{init: {'theme':'dark'}}%%

flowchart LR

A["🛡 Sentinel"]

--> B["📡 Data Connectors"]

--> C["🚨 Analytics"]

--> D["📂 Incidents"]

--> E["🔍 Hunting"]

--> F["⚡ Automation"]

--> G["📊 Workbooks"]
```

---

# ✅ Validation

---

## Validation 1

Workspace Created

Expected:

```text
PASS
```

---

## Validation 2

Sentinel Enabled

Expected:

```text
PASS
```

---

## Validation 3

Analytics Blade Available

Expected:

```text
PASS
```

---

## Validation 4

Hunting Blade Available

Expected:

```text
PASS
```

---

## Validation 5

Automation Blade Available

Expected:

```text
PASS
```

---

# 📊 Useful Validation Queries

## Verify Workspace Connectivity

```kql
Heartbeat
| take 10
```

---

## Review Available Tables

```kql
search *
| summarize count() by $table
```

---

## Review Recent Events

```kql
AzureActivity
| limit 50
```

---

# 🛠 Troubleshooting

---

## Issue

Workspace Creation Failed

**Possible Cause**

Insufficient Azure Permissions

**Resolution**

Assign Contributor Rights

---

## Issue

Sentinel Enablement Fails

**Possible Cause**

Workspace Deployment Incomplete

**Resolution**

Verify Workspace Status

---

## Issue

Data Connectors Not Visible

**Possible Cause**

Sentinel Not Enabled

**Resolution**

Verify Sentinel Workspace Association

---

# 📸 Screenshots

```text
Lab01-01-AzurePortal.png
Lab01-02-ResourceGroupCreation.png
Lab01-03-WorkspaceCreation.png
Lab01-04-SentinelEnablement.png
Lab01-05-SentinelDashboard.png
Lab01-06-Validation.png
```

Store under:

```text
06-Microsoft-Sentinel
└── Screenshots
```

---

# 🏆 Lessons Learned

✅ Microsoft Sentinel depends on Log Analytics Workspace

✅ Sentinel provides cloud-native SIEM and SOAR

✅ Data Connectors ingest telemetry

✅ Analytics transform logs into detections

✅ Incidents provide investigation context

✅ Automation enables rapid response

✅ Proper planning improves deployment success

---

# 📚 Microsoft Learn References

Microsoft documents Microsoft Sentinel as a cloud-native SIEM and security operations platform, with deployment based on a Log Analytics workspace and supporting analytics, hunting, investigation, and automation capabilities. 【1-d7df5f】【2-ab306e】

- https://learn.microsoft.com/azure/sentinel/
- https://learn.microsoft.com/azure/sentinel/quickstart-onboard
- https://learn.microsoft.com/azure/azure-monitor/logs/log-analytics-workspace-overview

---

# ✅ Lab Completion Checklist

- [ ] Resource Group Created
- [ ] Log Analytics Workspace Created
- [ ] Sentinel Enabled
- [ ] Deployment Verified
- [ ] Dashboard Explored
- [ ] Validation Queries Executed
- [ ] Screenshots Captured
- [ ] Documentation Updated
- [ ] Lessons Learned Recorded

---

# 🚀 Next Lab

## Lab 02 – Data Connectors & Log Collection

Topics:

✅ Microsoft Entra ID Connector

✅ Defender XDR Connector

✅ Azure Activity Connector

✅ Office 365 Connector

✅ Third-Party Integrations

✅ Log Ingestion Validation

✅ Data Collection Architecture

✅ Security Monitoring Foundation
