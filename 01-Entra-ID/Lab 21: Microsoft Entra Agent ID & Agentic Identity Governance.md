# Lab 21: Microsoft Entra Agent ID & Agentic Identity Governance

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Entra%20Agent%20ID-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Agent ID & Agentic Identity Governance  
**Objective:** Demonstrate how to inventory and govern **AI Agent Identities** (including **Agent Identity Blueprints**, **Agent Identities**, **Sponsors/Owners**, and **Least Privilege** scoped permissions) in **Microsoft Entra ID**, evaluate agent access with **Conditional Access** (staged in **Report-only** mode first with **break-glass** emergency access accounts excluded), and verify agent authentication, lifecycle, and audit telemetry in **Entra Sign-in Logs**, **Audit Logs**, and **Microsoft Sentinel**.

> [!NOTE]
> **Lab Focus:** Governing autonomous and assistive **AI Agents** as first-class identities under **Zero Trust** (*Verify Explicitly*, *Use Least Privilege*, and *Assume Breach*) with clear sponsorship, least-privilege tool/resource permissions, and full log auditability.

---

## Business Requirement

Organizations rapidly deploy AI agents across productivity assistants, custom apps, and automated workflows. When AI agents lack distinct identities, clear human sponsors/owners, or tightly scoped permissions—or inherit overly broad access—shadow agent sprawl and over-privileged tool/data access create serious security blind spots. Customers need **Microsoft Entra Agent ID** and **Entra ID Governance** controls to track agent identities, enforce **Least Privilege** on delegated and application-only calls, and monitor agent activity in **Entra Logs** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Eliminates unowned "shadow agents," enforces **Least Privilege** boundaries on AI agent tool/resource access, and provides auditable agent sign-in and lifecycle telemetry across **Microsoft Entra ID** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for AI agent identity, scoped permission, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra Agent ID** / **Entra ID Governance** capabilities enabled (plus **Microsoft Entra ID P1/P2** where Conditional Access or ID Protection controls are tested), along with a test agent identity or blueprint and sponsor/owner account.
- [x] **Administrator Access** — **Agent ID Administrator**, **Application Administrator**, **Cloud Application Administrator**, **Identity Governance Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

An **Agent Identity Blueprint** and its **Agent Identity** authenticate through **Microsoft Entra ID** (either in **application-only** mode or **delegated** mode on behalf of a signed-in user). **Microsoft Entra ID** enforces assigned sponsors/owners, **Least Privilege** permissions/roles, and **Conditional Access** policies (staged via **Report-only** before **On**, with **break-glass** accounts excluded), grants or blocks access to downstream tools/resources, and streams agent sign-in and audit telemetry to **Entra Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    Agent(["🤖 AI Agent Identity &<br/>Agent Identity Blueprint"]) --> EntraAgent["🔐 Microsoft Entra ID<br/>Agent Auth & Sponsor Governance"]
    EntraAgent --> PolicyGate{"🛡️ Access & Policy Gate<br/>Least Privilege & Conditional Access"}
    PolicyGate -->|"Permitted"| Tools(["🛠️ Downstream API / Tool / Data"])
    PolicyGate -->|"Denied"| Block(["🚫 Agent Access Blocked"])
    EntraAgent --> Logs(["📊 Agent Sign-In & Audit Logs"])
    PolicyGate --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style Agent fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style EntraAgent fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style PolicyGate fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Tools fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Block fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Inventory Agent Identity & Assign Sponsor / Owner
1. Sign in to the **Microsoft Entra admin center** with required administrative privileges, and verify two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **Entra ID > Agent ID** (or **Identity > Applications > Agent identities** / **Agent ID blueprints** as shown in your tenant) and locate or register a dedicated lab **agent identity**.
3. Assign a clear **Sponsor** / **Owner** to the agent identity and blueprint so lifecycle and access accountability are explicitly tracked.

### 2. Enforce Least-Privilege Scope & Stage Policy in Report-Only Mode First
1. Review the agent identity's permissions, roles, and target resources to ensure it has only the minimum **Least Privilege** access required for the lab scenario (distinguishing **application-only** vs. **delegated** access).
2. If applying a **Conditional Access** policy covering the agent identity or target resource, save it in **Report-only** mode first to inspect evaluation results, then switch **Enable policy** to **On** for the test scope.

### 3. Trigger Agent Test Run & Inspect Telemetry
1. Execute a controlled test invocation of the agent against its permitted (and/or restricted) target resource.
2. Inspect **Microsoft Entra ID > Monitoring & health > Sign-in logs** (filtering by agent identity / agent type) and **Audit logs** (plus **Microsoft Sentinel** if connected).

---

## Validation

How to verify success.

- [x] Confirm the test **Agent Identity** has an assigned **Sponsor** / **Owner**, scoped **Least Privilege** permissions, and no unapproved standing privileges.
- [x] Verify **Conditional Access** (staged in **Report-only** mode first before **On**) and permission checks behave as expected while **break-glass** accounts remain excluded.
- [x] Inspect **Entra Sign-in logs** and **Audit logs** (plus **Microsoft Sentinel** if connected) to confirm agent authentication, blueprint/agent identity correlation, and audit events are recorded.

> [!TIP]
> **Verification Tip:** Filter **Sign-in logs** and **Audit logs** by the test **Agent Identity** (or blueprint/agent object ID) right after running a test prompt/tool call to verify token issuance and any policy or permission denials.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Agent identity cannot access a downstream API, tool, or resource</summary>
<br>

- Verify the **Agent Identity** (not just the parent blueprint or user) has the required scoped permission or role assignment on the target resource, and check whether the call uses **application-only** or **delegated** authorization.

</details>

<details>
<summary><strong>Issue 2:</strong> Agent identity or blueprint does not appear in expected Entra blades or logs</summary>
<br>

- Confirm tenant licensing/preview availability for **Microsoft Entra Agent ID**, verify the agent authenticated against **Microsoft Entra ID**, and check **Sign-in logs** and **Audit logs** with appropriate filters.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or governance testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** emergency access account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Agent Scope & Lockout Safeguard:** Avoid granting broad tenant-wide or write-all permissions to AI agents without explicit justification, keep cloud-only **break-glass** accounts excluded from restrictive policies, and test **Conditional Access** policies in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Entra Agent ID** inventory showing test agent identity and **Sponsor / Owner** | `![Entra Agent ID Inventory](./images/entra-agent-id-inventory.png)` |
| **Step 2** | Scoped **Least Privilege** permissions and **Report-only** / **On** policy configuration | `![Entra Agent Permissions & Policy](./images/entra-agent-permissions-policy.png)` |
| **Validation** | **Entra Sign-in logs** and **Audit logs** confirming agent activity | `![Entra Agent Validation Logs](./images/entra-agent-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Treating **AI Agents** as governed **Entra Agent ID** identities—with explicit sponsors, **Least Privilege** tool scopes, and clear **delegated** vs. **application-only** boundaries—prevents unmonitored agent sprawl.
- **Key Takeaway 2:** Combining agent identity governance with **Report-only** policy staging, **break-glass** exclusions, and **Sign-in / Audit / Sentinel** telemetry makes autonomous agent activity transparent and auditable.

---

## References

Microsoft Learn references.

- [What is Microsoft Entra Agent ID?](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id)
- [Microsoft Entra ID Governance overview](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview)
- [Workload identities overview](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview)
