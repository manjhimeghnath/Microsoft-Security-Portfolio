# Lab 18: Microsoft Entra ID Conditional Access Baseline Policies & Break-Glass Architecture

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Conditional%20Access-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Conditional Access Baseline Policies & Break-Glass Architecture  
**Objective:** Demonstrate how to establish at least two cloud-only **break-glass** emergency access accounts with exclusions and monitoring, configure a baseline **Conditional Access** policy (such as requiring MFA for cloud apps or administrative portals) staged in **Report-only** mode before switching to **On**, and validate policy evaluation and sign-in/audit telemetry in **Sign-in Logs**, **Audit Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Building safe, repeatable **Conditional Access** enforcement under **Zero Trust** (*Verify Explicitly* and *Assume Breach*) using **Report-only** policy staging, scoped exclusions, and resilient **break-glass** emergency access accounts.

---

## Business Requirement

Enabling broad **Conditional Access** policies directly in **On** mode without **Report-only** validation or **break-glass** emergency access accounts risks locking out administrators or disrupting business sign-ins, while leaving policies in **Report-only** forever provides zero enforcement. Customers need a disciplined **Conditional Access** rollout pattern that verifies explicit signals (**Verify Explicitly**), protects emergency recovery paths (**break-glass**), and streams policy evaluation and sign-in events to **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Prevents administrative lockouts and unintended access disruptions during policy rollout, enforces explicit MFA/access controls once validated, and provides complete **Sign-in Logs**, **Audit Logs**, and **Microsoft Sentinel** visibility.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, policy, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID P1** (or P2) licensing enabled for **Conditional Access** policies and **Report-only** evaluation, plus a standard test user account with MFA registered.
- [x] **Administrator Access** — **Conditional Access Administrator** or **Global Administrator** permissions, plus at least two dedicated cloud-only **break-glass** emergency access accounts (with strong phishing-resistant/long credentials and sign-in monitoring).

---

## Architecture

A user initiates a sign-in to a cloud application or administrative resource in **Microsoft Entra ID**. **Conditional Access** evaluates **Users/Groups** (excluding **break-glass** emergency access accounts), **Target resources**, **Conditions**, and **Grant/Session** controls—first observing behavior in **Report-only** mode and then enforcing in **On** mode—while streaming policy decisions and sign-in/audit telemetry to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    User(["👤 Test User / Admin"]) --> CAEngine{"🛡️ Conditional Access Engine<br/>Report-Only -> On & Exclusions"}
    BreakGlass(["🚨 Break-Glass Accounts<br/>Excluded & Monitored"]) -.->|"Emergency Bypass"| CAEngine
    CAEngine -->|"Satisfied / Report-Only"| App(["☁️ Cloud App / Portal"])
    CAEngine -->|"Not Satisfied (On)"| Block(["🚫 Access Blocked"])
    CAEngine --> Logs(["📊 Sign-In & Audit Logs"])
    BreakGlass --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style User fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style CAEngine fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style BreakGlass fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Prepare Break-Glass Emergency Access Accounts & Exclusions
1. Sign in to the **Microsoft Entra admin center** as a **Conditional Access Administrator** or **Global Administrator**.
2. Confirm two cloud-only **break-glass** emergency access accounts are created, excluded from restrictive **Conditional Access** policies, and covered by sign-in alerting/monitoring.

### 2. Create Conditional Access Policy in Report-Only Mode First
1. Navigate to **Protection > Conditional Access > Policies > + New policy** and name the policy (for example, `CA01-Baseline-MFA-CloudApps`).
2. Under **Users**, include your test group (or **All users** scoped to a lab test group first) and **Exclude** your **break-glass** emergency access accounts.
3. Under **Target resources > Cloud apps**, select target cloud applications, and under **Access controls > Grant**, select **Grant access** and check **Require multifactor authentication**.
4. Set **Enable policy** to **Report-only** first, save the policy, and run a test sign-in to observe **Report-only** evaluation before switching **Enable policy** to **On** for the test scope.

### 3. Validate Enforcement & Sign-In / Audit Telemetry
1. Switch the test policy from **Report-only** to **On** for the test user/group and perform a sign-in test (verifying MFA prompt and access result).
2. Inspect **Sign-in logs** (under the **Conditional Access** tab) and **Audit logs** (and
