# Lab 24: Microsoft Entra ID Device Join, Registration & Device-Based Access Control

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Device%20Identity-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/devices/overview)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Device Join, Registration & Device-Based Access Control  
**Objective:** Demonstrate how to configure **Microsoft Entra ID** device settings and inspect **Microsoft Entra joined** vs. **Microsoft Entra registered** device identities, evaluate device state/compliance in **Conditional Access** (staged in **Report-only** mode first before **On**, with **break-glass** emergency access accounts excluded), and verify device registration, sign-in, and audit events in **Entra Devices / Sign-in Logs / Audit Logs** and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Establishing trustworthy device posture under **Zero Trust** (*Verify Explicitly* and *Assume Breach*) so device identity and policy enforcement are clear and auditable.

---

## Business Requirement

Organizations allow employees to sign in from corporate laptops and personal/BYOD endpoints. Without clear device settings, device identity visibility, and device-aware **Conditional Access**, unmanaged or non-compliant devices can access sensitive cloud resources unchecked. Customers need **Microsoft Entra ID** device management and **Conditional Access** device controls to govern device join/registration, verify device posture safely, and monitor device sign-ins and changes in **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Improves device identity visibility and access control under **Verify Explicitly**, prevents unintended lockouts through **Report-only** staging and **break-glass** exclusions, and centralizes device telemetry in **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for device identity, policy, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID** device settings and **Microsoft Entra ID P1** (or P2) for **Conditional Access** device/compliance controls, plus a test user account and test endpoint/device.
- [x] **Administrator Access** — **Cloud Device Administrator**, **Conditional Access Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

A test endpoint registers or joins **Microsoft Entra ID** and authenticates a user session. **Microsoft Entra ID** evaluates device identity properties, device settings, and **Conditional Access** device/grant controls (staged via **Report-only** before **On**, with **break-glass** accounts excluded), permits or blocks access to cloud resources, and streams device, sign-in, and audit events to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Device(["💻 Test Endpoint<br/>Entra Joined / Registered"]) --> EntraDev["🔐 Microsoft Entra ID<br/>Device Identity & Settings"]
    EntraDev --> CA{"🛡️ Conditional Access<br/>Device Controls & Exclusions"}
    CA -->|"Satisfied / Report-Only"| App(["☁️ Cloud App / Resource"])
    CA -->|"Not Satisfied (On)"| Block(["🚫 Access Blocked"])
    EntraDev --> Logs(["📊 Device, Sign-In & Audit Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style Device fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraDev fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Review Device Settings & Confirm Break-Glass Exclusions
1. Sign in to the **Microsoft Entra admin center** as a **Cloud Device Administrator**, **Conditional Access Administrator**, or **Global Administrator**.
2. Navigate to **Devices > Settings > Device settings** and review **Users may join devices to Microsoft Entra** and **Users may register their devices with Microsoft Entra** for your test environment.
3. Confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.

### 2. Join or Register Test Device & Stage Conditional Access in Report-Only Mode First
1. On your test device, join or register the device with your test user's **Microsoft Entra ID** account and confirm the device record appears under **Devices > All devices** with expected join type (`Microsoft Entra joined` or `Microsoft Entra registered`) and enabled state.
2. Navigate to **Protection > Conditional Access > Policies > + New policy**, scope **Users** to your test group (excluding **break-glass** accounts), select target cloud apps, configure device/grant conditions for your lab scenario, save in **Report-only** mode first to review evaluation, and then switch **Enable policy** to **On** for the test scope.

### 3. Validate Device Sign-In & Audit Telemetry
1. Sign in from the test device to the target cloud application and verify the expected access outcome.
2. Inspect **Devices > All devices** (device details), **Sign-in logs** (under **Device info** and **Conditional Access**), and **Audit logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm the test device appears under **Devices > All devices** with the expected join/registration type and active status.
- [x] Verify **Conditional Access** evaluation (staged in **Report-only** mode first before **On**) behaves as expected for the test device/user while **break-glass** accounts remain excluded.
- [x] Inspect **Entra Sign-in logs** (including **Device info** and **Conditional Access** tabs) and **Audit logs** (plus **Microsoft Sentinel** if connected) to confirm device registration, sign-in, and policy events are recorded.

> [!TIP]
> **Verification Tip:** Open a sign-in entry in **Sign-in logs** and select the **Device info** tab to confirm **Device ID**, **Join type** (`Microsoft Entra joined` / `Microsoft Entra registered`), and compliance/management status reported during sign-in.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Device fails to join or register with Microsoft Entra ID</summary>
<br>

- Check **Devices > Settings > Device settings** to confirm users are permitted to join or register devices, verify network reachability to Microsoft Entra endpoints, and check whether local/MDM limits or conflicting device states block enrollment.

</details>

<details>
<summary><strong>Issue 2:</strong> Device-based Conditional Access policy does not match or blocks unexpectedly</summary>
<br>

- Verify whether the policy is in **Report-only** or **On** mode, check the **Device info** and **Conditional Access** tabs in **Sign-in logs**, and confirm the device's join/compliance state matches the policy requirement.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during device or Conditional Access testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Device & Lockout Safeguard:** Test device-requiring **Conditional Access** policies on a scoped pilot group in **Report-only** mode before switching to **On**, and always keep cloud-only **break-glass** emergency access accounts excluded and monitored.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Devices > Device settings** and registered/joined test device in **All devices** | `![Entra Device Settings & Inventory](./images/entra-device-settings-inventory.png)` |
| **Step 2** | **Conditional Access** device policy in **Report-only** and **On** states | `![Entra Device CA Policy](./images/entra-device-ca-policy.png)` |
| **Validation** | **Sign-in logs** (**Device info** & **Conditional Access**) and **Audit logs** | `![Entra Device Validation Logs](./images/entra-device-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Distinguishing **Microsoft Entra joined** vs. **Microsoft Entra registered** devices and governing **Device settings** gives clear control over how endpoints connect to organizational resources.
- **Key Takeaway 2:** Pairing **Report-only** **Conditional Access** staging, **break-glass** exclusions, and **Device / Sign-in / Audit / Sentinel** telemetry keeps device-based access enforcement safe and auditable.

---

## References

Microsoft Learn references.

- [Manage device identities in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/devices/overview)
- [Configure device settings in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/devices/device-management-entra-settings)
- [Require compliant, Microsoft Entra hybrid joined, or Microsoft Entra joined device in Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/howto-conditional-access-policy-compliant-device)
