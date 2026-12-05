# Lab 3: Microsoft Entra External Identities — Guest Invitation & Governance

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-External%20Identities-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/external-id/what-is-b2b)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/identity-and-access-administrator/)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra External Identities — Guest Invitation & Governance  
**Objective:** Demonstrate how to configure **External Identities (B2B collaboration)** settings in **Microsoft Entra ID**, invite and onboard an **External Guest User**, scope guest access via a dedicated group/application, and verify guest sign-in, policy evaluation, and audit logs while keeping **break-glass** emergency access accounts excluded.

> [!NOTE]
> **Lab Focus:** Onboarding external collaborators safely under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) so guest users receive only scoped access and remain fully auditable.

---

## Business Requirement

Organizations routinely collaborate with external partners, consultants, contractors, and vendors across shared applications and resources. Allowing unrestricted guest invitations or granting guests broad directory/tenant privileges creates data exposure and identity sprawl. Customers need **Microsoft Entra External Identities** to control who can invite guests, restrict guest directory permissions, apply **Conditional Access / MFA** to external sign-ins, and track guest activity in **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Enables secure external collaboration without sacrificing **Least Privilege** or visibility, while maintaining clean **Audit Logs**, **Sign-in Logs**, and **Microsoft Sentinel** telemetry for compliance and incident response.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity and collaboration testing.
- [x] **Microsoft Entra ID** — Tenant configured with **External Identities** B2B collaboration settings and **Microsoft Entra ID P1** (or Governance) where **Conditional Access** or guest governance policies are applied.
- [x] **Administrator Access** — **Guest Inviter**, **User Administrator**, **Conditional Access Administrator**, or **Global Administrator** permissions, plus an external email address/account to test guest redemption and excluded **break-glass** emergency access accounts.

---

## Architecture

An administrator or authorized inviter sends a B2B invitation in **Microsoft Entra ID** to an **External Guest User**. Upon redemption, the guest receives a `Guest` user object in the resource tenant with restricted directory permissions, belongs to a scoped group/app assignment, and is evaluated against **Conditional Access** (staged via **Report-only** before enforcement, with **break-glass** accounts excluded). Guest sign-ins, invitation redemptions, and policy decisions stream to **Entra Audit & Sign-In Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Inviter(["👤 Admin / Inviter"]) --> EntraB2B["🔐 Entra External ID<br/>B2B Invitation & Settings"]
    EntraB2B --> Guest(["🌐 External Guest User<br/>(Invitation Redemption)"])
    Guest --> CA{"🛡️ Conditional Access<br/>& Scoped Group/App"}
    CA -->|"Permitted"| App(["☁️ Governed App / Resource"])
    CA -->|"Denied"| Block(["🚫 Access Blocked"])
    EntraB2B --> Logs(["📊 Audit & Sign-In Logs"])
    CA --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style Inviter fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraB2B fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Guest fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style CA fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Review External Collaboration Settings & Break-Glass Exclusions
1. Sign in to the **Microsoft Entra admin center** with required administrative privileges.
2. Navigate to **External Identities > External collaboration settings** and review **Guest user access** (restricting guest permissions to limited/most-restrictive access) and **Guest invite restrictions**.
3. Confirm two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.

### 2. Invite an External Guest User & Scope Access
1. Go to **Users > All users > New user > Invite external user** (or **External Identities > All users > Invite external user**).
2. Enter the external user's display name, email address, and optional message, and assign them to a dedicated **Guest** security group or target application rather than broad administrative roles.
3. Send the invitation and note the created guest user object (`User type = Guest`).

### 3. Redeem Invitation & Test Conditional Access / Sign-In Flow
1. Open the invitation link from the external test account and complete **Invitation redemption** (and any required one-time passcode or MFA challenge).
2. Sign in to the scoped application or portal as the guest user, and verify any related **Conditional Access** policy is tested in **Report-only** mode before switching to **On** for external/guest users.

---

## Validation

How to verify success.

- [x] Confirm the invited external user appears under **Users > All users** with `User type = Guest` and transitions to `Accepted` / active redemption status after accepting the invite.
- [x] Verify the guest can access only the assigned group/application and cannot browse unrestricted directory data or access out-of-scope resources.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (for invitation and redemption events) and **Sign-in logs** (filtering by `User type` = `Guest` and checking **Conditional Access** evaluation), plus **Microsoft Sentinel** if connected.

> [!TIP]
> **Verification Tip:** Filter **Sign-in logs** by **User type: Guest** right after redemption to confirm authentication method, **Conditional Access** result, and cross-tenant/guest sign-in details.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Guest invitation cannot be sent or user is blocked during redemption</summary>
<br>

- Check **External Identities > External collaboration settings** for guest invitation restrictions, allowed/blocked domains, or tenant collaboration settings.
- Confirm the inviter holds **Guest Inviter**, **User Administrator**, or **Global Administrator** permissions.

</details>

<details>
<summary><strong>Issue 2:</strong> Guest user is blocked by Conditional Access or MFA</summary>
<br>

- Review the guest's **Sign-in logs** under the **Conditional Access** tab to see which policy applied (such as requiring MFA for guest users or external networks).
- Confirm whether the policy is in **Report-only** or **On** mode and verify **break-glass** exclusions are untouched.

</details>

<details>
<summary><strong>Issue 3:</strong> Guest has overly broad directory visibility</summary>
<br>

- Verify **Guest user access restrictions** under **External collaboration settings** are set to **Guest user access is restricted to properties and memberships of their own directory objects** (or the most restrictive option supported for your scenario).

</details>

> [!WARNING]
> **Least Privilege & Lockout Safety:** Never assign **Global Administrator** or broad privileged roles to external guest users, and always test guest **Conditional Access** policies in **Report-only** mode first while keeping **break-glass** accounts excluded.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | External collaboration settings and guest access restrictions | `![External Collaboration Settings](./images/entra-guest-collab-settings.png)` |
| **Step 2** | Guest user invitation form and scoped group/app assignment | `![Guest User Invitation](./images/entra-guest-invite.png)` |
| **Validation** | Guest user redemption status and Sign-in / Audit logs | `![Guest Validation Logs](./images/entra-guest-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Restricting guest directory permissions and scoping guests to specific groups or apps enforces **Least Privilege** while still supporting seamless B2B collaboration.
- **Key Takeaway 2:** Validating guest **Conditional Access** policies in **Report-only** mode and reviewing **Guest** sign-in and audit logs ensures external access stays both usable and auditable.

---

## References

Microsoft Learn references.

- [What is external ID in Microsoft Entra?](https://learn.microsoft.com/en-us/entra/external-id/what-is-b2b)
- [Configure external collaboration settings in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/external-id/external-collaboration-settings-configure)
- [Add B2B collaboration guest users in the Microsoft Entra admin center](https://learn.microsoft.com/en-us/entra/external-id/add-users-through-v1-experience)
