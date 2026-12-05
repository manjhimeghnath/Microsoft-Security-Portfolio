# Lab 23: Microsoft Entra Global Secure Access (Private Access, Internet Access & M365 Traffic Profile)

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Global%20Secure%20Access-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Global Secure Access (Private Access, Internet Access & M365 Traffic Profile)  
**Objective:** Demonstrate how to review and enable **Microsoft Entra Global Secure Access** traffic forwarding profiles (**Private Access**, **Internet Access**, and the **Microsoft 365** traffic profile), deploy the **Global Secure Access client** on a test endpoint, evaluate traffic alongside **Conditional Access** (staged in **Report-only** mode first before **On**, with **break-glass** emergency access accounts excluded), and verify connection, sign-in, and audit telemetry in **Entra Traffic Logs / Sign-in Logs / Audit Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Combining identity-aware network access (**Global Secure Access**) with **Conditional Access** under **Zero Trust** (*Verify Explicitly* and *Assume Breach*) so private resources, internet destinations, and Microsoft 365 traffic are governed cleanly without over-exposing networks.

---

## Business Requirement

Legacy VPNs and flat network perimeters often grant broad network reach once a user connects, while unmonitored outbound internet traffic and inconsistent Microsoft 365 routing create security and performance gaps. Customers need **Microsoft Entra Global Secure Access** to route **Private Access** (internal/hybrid apps), **Internet Access**, and **Microsoft 365** traffic through identity-aware forwarding profiles, enforce **Conditional Access** policies, and stream logs into **Microsoft Entra ID** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Replaces broad network trust with identity-centric **Private Access**, **Internet Access**, and **Microsoft 365** traffic profiles, enforces **Conditional Access** safely, and centralizes traffic and sign-in audit telemetry.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for Global Secure Access, private/cloud resources, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra Global Secure Access** enabled/licensed (and **Microsoft Entra ID P1/P2** for **Conditional Access** policies), plus a test user and test endpoint with the **Global Secure Access client** installed.
- [x] **Administrator Access** — **Global Secure Access Administrator**, **Conditional Access Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

A test user on an endpoint running the **Global Secure Access client** connects to target destinations. **Global Secure Access** evaluates forwarding profiles (**Private Access**, **Internet Access**, and **Microsoft 365** traffic profile) and **Conditional Access** policies (staged via **Report-only** before **On**, with **break-glass** accounts excluded), permits or blocks access, and streams traffic, sign-in, and audit telemetry to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Client(["💻 Test Endpoint & User<br/>Global Secure Access Client"]) --> GSA{"🌐 Global Secure Access<br/>Private Access, Internet & M365 Profiles"}
    GSA --> CA{"🛡️ Conditional Access<br/>& Break-Glass Exclusions"}
    CA -->|"Permitted"| Dest(["☁️ Private App / M365 / Web"])
    CA -->|"Denied"| Block(["🚫 Access Blocked"])
    GSA --> Logs(["📊 GSA Traffic, Sign-In & Audit Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style Client fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style GSA fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Dest fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Verify Break-Glass Exclusions & Configure Traffic Forwarding Profiles
1. Sign in to the **Microsoft Entra admin center** as a **Global Secure Access Administrator** or **Global Administrator**, and confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **Global Secure Access > Connect > Traffic forwarding** and inspect/enable the **Microsoft 365** profile, **Private access** profile, and **Internet access** profile for your test scope as required by the lab.

### 2. Deploy GSA Client & Stage Conditional Access in Report-Only Mode First
1. Install and sign in with the test user on the **Global Secure Access client** on your test endpoint and confirm active connection status.
2. If pairing with a **Conditional Access** policy (such as network/location or compliant/trusted access controls), save the policy in **Report-only** mode first to verify evaluation, then switch **Enable policy** to **On** for the test scope.

### 3. Test Traffic Routing & Inspect Telemetry
1. Access a scoped **Private access**, **Internet access**, or **Microsoft 365** destination from the test endpoint.
2. Inspect **Global Secure Access > Monitoring > Traffic logs**, **Entra Sign-in logs**, and **Audit logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm the **Global Secure Access client** shows a healthy connected state for the test user and the relevant forwarding profiles (**Microsoft 365**, **Private access**, **Internet access**) are active for the test scope.
- [x] Verify **Conditional Access** evaluation (staged in **Report-only** mode first before **On**) behaves as expected while **break-glass** accounts remain excluded.
- [x] Inspect **Global Secure Access Traffic logs**, **Sign-in logs**, and **Audit logs** (plus **Microsoft Sentinel** if connected) to confirm traffic, policy, and audit events are recorded.

> [!TIP]
> **Verification Tip:** Check both the **Global Secure Access client** status on the endpoint and **Global Secure Access > Monitoring > Traffic logs** right after testing a destination to confirm which forwarding profile handled the traffic.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Global Secure Access client fails to connect or profiles show inactive</summary>
<br>

- Verify licensing/enablement for **Microsoft Entra Global Secure Access**, confirm the test user is assigned/included in the forwarding profile scope, and check client health/network connectivity on the endpoint.

</details>

<details>
<summary><strong>Issue 2:</strong> Traffic or sign-in does not match expected policy behavior</summary>
<br>

- Confirm whether the **Conditional Access** policy is in **Report-only** or **On** mode, verify user inclusions/exclusions, and check **Traffic logs** and **Sign-in logs**.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or network access testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Rollout & Lockout Safeguard:** Enable **Global Secure Access** forwarding profiles and related **Conditional Access** policies on a scoped test group first, stage **Conditional Access** changes in **Report-only** mode before switching to **On**, and keep cloud-only **break-glass** emergency access accounts excluded.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Global Secure Access > Traffic forwarding** (**Microsoft 365**, **Private access**, **Internet access**) | `![Entra GSA Traffic Forwarding](./images/entra-gsa-traffic-forwarding.png)` |
| **Step 2** | **Global Secure Access client** connected status and **Report-only** / **On** policy | `![Entra GSA Client & Policy](./images/entra-gsa-client-policy.png)` |
| **Validation** | **GSA Traffic logs**, **Sign-in logs**, and **Audit logs** confirming telemetry | `![Entra GSA Validation Logs](./images/entra-gsa-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** **Microsoft Entra Global Secure Access** brings identity context to **Private Access**, **Internet Access**, and **Microsoft 365** traffic profiles so network access aligns with **Zero Trust** rather than relying solely on broad network trust.
- **Key Takeaway 2:** Pairing **Report-only** **Conditional Access** staging, **break-glass** exclusions, and **Traffic / Sign-in / Audit / Sentinel** logs keeps rollout safe and observable.

---

## References

Microsoft Learn references.

- [What is Global Secure Access?](https://learn.microsoft.com/en-us/entra/global-secure-access/overview-what-is-global-secure-access)
- [Configure traffic forwarding profiles](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-traffic-forwarding-profiles)
- [Install the Global Secure Access client for Windows](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-install-windows-client)
