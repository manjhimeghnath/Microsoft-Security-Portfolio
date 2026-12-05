# Lab 11: Microsoft Entra ID Custom Security Attributes & Attribute-Based Access Control (ABAC)

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Use%20Least%20Privilege%20%7C%20ABAC-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Custom%20Security%20Attributes-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/custom-security-attributes/overview)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Custom Security Attributes & Attribute-Based Access Control (ABAC)  
**Objective:** Demonstrate how to define **Custom Security Attributes** (attribute sets and attributes) in **Microsoft Entra ID**, assign attribute values to users, groups, or enterprise applications, enforce **Attribute-Based Access Control (ABAC)** and scoped access (with **Conditional Access** staged in **Report-only** mode first and **break-glass** emergency access accounts excluded), and verify attribute and access events in **Audit Logs**, **Sign-in Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Using governed **Custom Security Attributes** to support **ABAC** and **Use Least Privilege** under **Zero Trust** without multiplying static groups or over-scoping administrative roles.

---

## Business Requirement

Standard directory attributes (such as `department`, `jobTitle`, or `country`) often lack security-specific context or are populated inconsistently, making it hard to scope roles or sensitive access accurately. Customers need **Microsoft Entra ID Custom Security Attributes** to attach governed security metadata to identities and resources, apply **ABAC** conditions to restrict access cleanly, and track attribute definitions, assignments, and sign-in/audit activity across **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Improves authorization precision under **Least Privilege**, reduces group and role sprawl, and provides clear auditability for compliance and security operations.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity, ABAC, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant configured with **Microsoft Entra ID P1** or **P2** licensing (required for custom security attributes and dynamic/conditional features), plus test user/group/application identities.
- [x] **Administrator Access** — **Attribute Definition Administrator** and **Attribute Assignment Administrator** permissions (or **Global Administrator**), plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

Governed **Custom Security Attributes** are created inside an **Attribute Set** in **Microsoft Entra ID** and assigned to target users, groups, or enterprise applications. **ABAC** and access/policy checks (with **Conditional Access** staged in **Report-only** mode before **On** and **break-glass** accounts excluded) evaluate these attributes when granting or denying access, while all attribute definitions, value assignments, and sign-in/audit events stream to **Entra Audit & Sign-In Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    AttrAdmin(["🔑 Attribute Admin"]) --> AttrSet["🏷️ Custom Security Attributes<br/>Attribute Set & Key-Value"]
    AttrSet --> Target(["👤 Test User / Group / App"])
    Target --> ABAC{"🛡️ ABAC & Policy Gate<br/>Attribute Condition & CA"}
    ABAC -->|"Permitted"| App(["☁️ Governed App / Resource"])
    ABAC -->|"Denied"| Block(["🚫 Access Blocked"])
    AttrSet --> Logs(["📊 Audit & Sign-In Logs"])
    ABAC --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style AttrAdmin fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style AttrSet fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Target fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style ABAC fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style App fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Create Attribute Set & Custom Security Attribute
1. Sign in to the **Microsoft Entra admin center** as an **Attribute Definition Administrator** or **Global Administrator**.
2. Navigate to **Entra ID > Custom security attributes**, create an **Attribute set** (for example, `LabSecurityAttributes` with a defined maximum attribute count), and add a **Custom security attribute** (for example, `AccessTier` with predefined allowed values such as `Tier1` and `Tier2`).
3. Verify two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.

### 2. Assign Attribute Value & Apply ABAC / Policy Scope
1. Using **Attribute Assignment Administrator** (or **Global Administrator**) permissions, assign the custom security attribute to your test user under **Users > All users > [Test User] > Custom security attributes** (or to the target group/enterprise application).
2. Configure your target **ABAC** role assignment condition or policy scope using the attribute value, and stage any related **Conditional Access** policy in **Report-only** mode first before switching **Enable policy** to **On** for the test scope.

### 3. Validate Access & Audit Telemetry
1. Sign in with the test user (and compare against a second test user without the matching attribute value) against the scoped resource or application.
2. Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** and **Sign-in logs** (and **Microsoft Sentinel** if connected) to verify attribute and access evaluation events.

---

## Validation

How to verify success.

- [x] Confirm the **Attribute set** and **Custom security attribute** exist under **Entra ID > Custom security attributes** and are populated with expected values on the test user, group, or application.
- [x] Verify **ABAC** / policy evaluation behaves as expected for matching vs. non-matching test accounts (with **Conditional Access** staged in **Report-only** mode before **On**) while **break-glass** accounts remain excluded.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (for attribute definition and assignment events) and **Sign-in logs** (plus **Microsoft Sentinel** if connected) to confirm full event recording.

> [!TIP]
> **Verification Tip:** Filter **Audit logs** right after creating an attribute set or assigning a custom security attribute to confirm exact actor, target object, and attribute metadata changes.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Custom security attributes blade is missing, disabled, or cannot be edited</summary>
<br>

- Verify **Microsoft Entra ID P1/P2** licensing is active on the tenant and check that your account has **Attribute Definition Administrator** (to define sets/attributes) or **Attribute Assignment Administrator** (to assign values).

</details>

<details>
<summary><strong>Issue 2:</strong> ABAC condition or policy does not reflect the assigned attribute</summary>
<br>

- Confirm the attribute value is saved on the exact user, group, or service principal targeted by the rule, allow time for evaluation/session refresh, and check **Report-only** vs. **On** policy state.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or access testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Governance & Lockout Safeguard:** Plan attribute sets and predefined values carefully—custom security attributes cannot be deleted once defined (only deactivated)—and always keep **break-glass** accounts excluded and test **Conditional Access** policies in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Custom security attributes** attribute set and attribute definition | `![Entra CSA Definition](./images/entra-csa-definition.png)` |
| **Step 2** | Custom security attribute assignment on test user, group, or application | `![Entra CSA Assignment](./images/entra-csa-assignment.png)` |
| **Validation** | Entra Audit logs and Sign-in logs confirming ABAC and attribute events | `![Entra CSA Validation](./images/entra-csa-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** **Custom Security Attributes** let teams enforce **ABAC** and **Least Privilege** using structured, security-governed attributes rather than overloading business profile fields or multiplying static groups.
- **Key Takeaway 2:** Separating attribute definition and assignment roles—paired with **Report-only** staging, **break-glass** exclusions, and **Audit / Sign-in / Sentinel** logs—keeps attribute-based controls safe and auditable.

---

## References

Microsoft Learn references.

- [What are custom security attributes in Microsoft Entra ID?](https://learn.microsoft.com/en-us/entra/identity/custom-security-attributes/overview)
- [Add or deactivate your custom security attributes in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/custom-security-attributes/add-deactivate)
- [Attribute-based access control (ABAC) in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/concept-abac)
