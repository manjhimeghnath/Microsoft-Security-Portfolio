# Microsoft Entra Conditional Access: Signals, Grant Controls & Session Controls

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Policy%20Engine-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Conditional%20Access-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
[![IAM](https://img.shields.io/badge/IAM-Access%20Governance-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/)

---

## Overview

**Conditional Access** is the policy engine in **Microsoft Entra ID** that evaluates context **signals** during authentication and enforces **grant controls** or **session controls** to apply Zero Trust principles (*Verify Explicitly* and *Use Least Privilege*).

> [!IMPORTANT]
> **Grant controls** decide whether access is allowed or blocked (and under what identity/device conditions). **Session controls** govern how the active session behaves once access is permitted.

---

## Conditional Access Mapping Table

| Scenario / Access Context | Input Signals Evaluated | Grant Controls (Access Decision) | Session Controls (In-Session Governance) |
| :--- | :--- | :--- | :--- |
| **Standard Cloud App Sign-In** | • **User / Group:** Standard or guest user<br>• **Cloud App:** Microsoft 365 / SaaS app<br>• **Device Platform:** Windows, macOS, iOS, Android | • **Grant access**<br>• **Require multifactor authentication** (or **Authentication strength**) | • **Sign-in frequency:** Periodic re-authentication (e.g., every 24 hours or 7 days)<br>• **Persistent browser session:** Control *Stay signed in?* prompt |
| **High-Risk User or Sign-In** | • **User Risk:** High / Medium (Entra ID Protection)<br>• **Sign-In Risk:** High / Medium (anomalous travel, Tor, leaked creds) | • **Block access** (for severe/unremediated risk), **OR**<br>• **Require multifactor authentication** + **Require password change** (risk remediation) | • **Sign-in frequency:** Every time (forces fresh evaluation)<br>• **Disable resilience defaults** (when strict enforcement is required) |
| **Unmanaged / BYOD Endpoint** | • **Device:** Not hybrid-joined or not marked compliant<br>• **Client App:** Browser or mobile app | • **Require device to be marked as compliant**, **OR**<br>• **Require approved client app** + **Require app protection policy** (MAM) | • **Use App Enforced Restrictions** (e.g., block download/print in Exchange / SharePoint)<br>• **Conditional Access App Control** (monitor/block risky actions via proxy) |
| **Untrusted / High-Risk Location** | • **Locations:** Outside named corporate/trusted IP ranges or restricted countries<br>• **Device / App:** External sign-in attempt | • **Block access** for restricted regions, **OR**<br>• **Require multifactor authentication** + **Require compliant device** | • **Sign-in frequency:** Shortened session lifetime<br>• **Continuous Access Evaluation (CAE):** Immediate token revocation on policy/network change |
| **Privileged / Admin Access** | • **User / Role:** Global Administrator, Privileged Role Admin, Security Admin<br>• **Target Resource:** Entra admin portals, Azure management | • **Block legacy authentication**<br>• **Require phishing-resistant authentication strength** (FIDO2, Windows Hello)<br>• **Require compliant / hybrid-joined device** | • **Sign-in frequency:** Short interval (e.g., 1–4 hours)<br>• **Customize continuous access evaluation:** Strict enforcement |
| **Legacy Authentication Protocol** | • **Client Apps:** Exchange ActiveSync, POP3, IMAP, legacy auth clients<br>• **Cloud App:** All cloud apps | • **Block access** (prevents MFA bypass on legacy protocols) | • Not applicable when **Block access** is enforced (blocks token issuance) |

---

## Policy Evaluation Flow

```mermaid
flowchart LR
    Signals(["📡 Signals<br/>User, App, Device,<br/>Location, Risk"]) --> CA{"🛡️ Conditional Access<br/>Policy Engine"}
    CA -->|"Deny"| Block(["🚫 Block Access"])
    CA -->|"Require Controls"| Grant(["✅ Grant Controls<br/>MFA, Compliant Device,<br/>Auth Strength"])
    Grant --> Session(["🔒 Session Controls<br/>Token Lifetime, CAE,<br/>App Restrictions"])
    Session --> App(["☁️ Target Application"])

    style Signals fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Grant fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Session fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style App fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
```

> [!TIP]
> **Deployment Best Practice:** Always test new Conditional Access policies in **Report-only** mode first, and exclude an **emergency access (break-glass)** account pair so you never lock yourself out of Microsoft Entra ID.
