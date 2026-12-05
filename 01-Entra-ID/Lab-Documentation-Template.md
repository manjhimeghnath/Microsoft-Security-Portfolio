# Lab Name

[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Lab%20Guide-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/)
[![Status](https://img.shields.io/badge/Lab%20Status-Ready%20for%20Execution-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/)

---

## Objective

Describe what this lab demonstrates.

> [!NOTE]
> **Lab Focus:** Summarize the core identity, authentication, authorization, or Zero Trust capability validated in this hands-on exercise.

---

## Business Requirement

Why would a customer need this solution?

> [!IMPORTANT]
> **Customer Value:** Explain the operational risk, compliance driver, or business outcome this architecture solves in an enterprise environment.

---

## Prerequisites

- [ ] **Azure Account** — Active subscription or sandbox access for related cloud resources.
- [ ] **Microsoft Entra ID** — Tenant configured with required licensing (such as Entra ID P1/P2 where applicable).
- [ ] **Administrator Access** — Appropriate Entra ID or role permissions (e.g., Global Administrator, Conditional Access Administrator, or Privileged Role Administrator).

---

## Architecture

Describe the architecture.

```mermaid
flowchart LR
    Identity(["👤 Identity / User"]) --> PolicyGate{"🛡️ Entra ID / Policy Gate"}
    PolicyGate -->|"Permitted"| Resource(["☁️ Target App / Resource"])
    PolicyGate -->|"Denied"| Blocked(["🚫 Access Blocked"])
    Resource --> Telemetry(["📊 Audit & Sign-In Logs"])

    style Identity fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style PolicyGate fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Resource fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Blocked fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Telemetry fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
```

---

## Implementation Steps

### 1. Step One
Detail the initial configuration step, portal navigation path, or CLI/PowerShell setup.

### 2. Step Two
Detail policy, role, group, or access control configuration.

### 3. Step Three
Detail finalization, scoping, or logging integration.

---

## Validation

How to verify success.

- [ ] Confirm expected sign-in, role activation, or access behavior using test accounts.
- [ ] Inspect **Microsoft Entra ID** sign-in and audit logs to verify policy evaluation and outcomes.
- [ ] Verify negative/block test cases behave as intended without unintended lockouts.

> [!TIP]
> **Verification Tip:** Test with both an in-scope test user and an excluded/break-glass verification procedure before marking the lab complete.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Policy or access rule does not apply as expected</summary>
<br>

- Check user/group membership, target resource scope, and condition filters.
- Review **Report-only** or sign-in log evaluation details for policy match reasons.

</details>

<details>
<summary><strong>Issue 2:</strong> Insufficient permissions or sign-in / MFA prompts blocked</summary>
<br>

- Confirm required administrative role assignments or PIM active eligibility.
- Verify registered authentication methods, device compliance state, and named locations.

</details>

> [!WARNING]
> **Avoid Lockouts:** Always maintain verified emergency access (break-glass) accounts and test restrictive policies carefully before broad enforcement.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Initial configuration or portal view | `![Step 1](./images/step-1.png)` |
| **Step 2** | Policy, role, or assignment configuration | `![Step 2](./images/step-2.png)` |
| **Validation** | Sign-in logs, audit logs, or test result | `![Validation](./images/validation.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Record design insights around least privilege, blast-radius reduction, or operational trade-offs.
- **Key Takeaway 2:** Note any edge cases discovered during testing and how they were resolved.

---

## References

Microsoft Learn references.

- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/)
- [Microsoft Entra Conditional Access Overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)

