# Lab 16: Microsoft Entra ID Access Reviews & Entitlement Management

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Identity%20Governance-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview)
[![SC-300 Alignment](https://img.shields.io/badge/Certification-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra ID Access Reviews & Entitlement Management  
**Objective:** Demonstrate how to organize resources into a **Catalog** and **Access Package** in **Microsoft Entra Entitlement Management**, govern request/approval and expiration lifecycles, run a recurring or scheduled **Access Review** on group or application access, and verify governance events in **Entra Audit Logs** and **Microsoft Sentinel** while keeping **break-glass** emergency access accounts excluded from restrictive policies.

> [!NOTE]
> **Lab Focus:** Automating access request governance and periodic recertification under **Zero Trust** (*Verify Explicitly* and *Use Least Privilege*) so users only get scoped access and do not keep standing entitlements indefinitely.

---

## Business Requirement

Organizations struggle with access creep when employees, contractors, or guests accumulate group and application memberships over time and no one checks whether that access is still needed. Manual spreadsheets and ad-hoc ticket approvals slow down onboarding while leaving stale permissions open. Customers need **Microsoft Entra Entitlement Management** and **Access Reviews** to package resources with explicit policies/approvers/expiration and periodically verify ongoing access with auditable logs in **Microsoft Entra ID** and **Microsoft Sentinel**.

> [!IMPORTANT]
> **Customer Value:** Enforces time-bound access and structured approval workflows, reduces stale or over-privileged access during audits, and records every request, review decision, and lifecycle change in **Audit Logs** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity governance, access lifecycle, and logging lab testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID Governance** (or **Entra ID P2** / **Microsoft Entra Suite** as required for entitlement management and access reviews), plus a test security group/application and a requester/reviewer test user.
- [x] **Administrator Access** — **Identity Governance Administrator**, **Catalog Owner**, **User Administrator**, or **Global Administrator** permissions, plus at least two excluded cloud-only **break-glass** emergency access accounts.

---

## Architecture

A **Catalog** groups target resources (such as a security group or enterprise application) in **Microsoft Entra Entitlement Management**, and an **Access Package** defines who can request access, who approves it, and when assignments expire. **Access Reviews** periodically prompt reviewers (or users/sponsors) to confirm or deny continued access. Any related **Conditional Access** policies (staged in **Report-only** mode first before **On**, with **break-glass** accounts excluded) govern access, while all lifecycle and review events stream to **Entra Audit Logs** and **Microsoft Sentinel**.

```mermaid
flowchart LR
    GovAdmin(["🔑 Governance Admin /<br/>Catalog Owner"]) --> Pkg["📦 Entra Entitlement Management<br/>Catalog, Access Package & Policy"]
    Requester(["👤 Requesting User"]) -->|"Requests Access"| Pkg
    Pkg -->|"Approval & Expiration"| Resource(["🛡️ Scoped Group / App"])
    Resource --> Review{"🔍 Access Review<br/>Approve / Deny Recertification"}
    Review -->|"Approved"| Resource
    Review -->|"Denied / Expired"| Revoke(["🚫 Access Revoked"])
    Pkg --> Logs(["📊 Entra Audit Logs"])
    Review --> Logs
    Logs --> Sentinel(["🚨 Microsoft Sentinel"])

    style GovAdmin fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Pkg fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Requester fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Resource fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Review fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Revoke fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
    style Sentinel fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f
```

---

## Implementation Steps

### 1. Create Catalog, Access Package & Confirm Break-Glass Exclusions
1. Sign in to the **Microsoft Entra admin center** as an **Identity Governance Administrator** or **Global Administrator**, and verify two cloud-only **break-glass** emergency access accounts remain excluded from restrictive policies and monitored via sign-in alerts.
2. Navigate to **ID Governance > Entitlement management > Catalogs > + New catalog**, create a lab catalog, and add a target security group or enterprise application as a resource.
3. Under **Access packages > + New access package**, select the resource from your catalog and create an assignment policy specifying eligible requestors, approver(s), and an expiration period (for example, `30` days or a short test duration).

### 2. Request, Approve & Verify Access Package Assignment
1. Sign in as the test requestor user (via **My Access** / access package request link), submit a request for the access package with justification, and then approve the request as the designated approver.
2. Confirm the user is granted membership/access to the underlying group or application.

### 3. Configure & Execute an Access Review
1. Navigate to **ID Governance > Access reviews > + New access review** (or create a review on the group/access package), select the target group/users, assign a reviewer, set duration/recurrence and upon-completion action if desired, and start the review.
2. Open the review as the reviewer, record an **Approve** or **Deny** decision for the test user, and verify the resulting state.

---

## Validation

How to verify success.

- [x] Confirm the **Catalog** and **Access Package** are created, a test user can request and receive access after approval, and expiration/review settings are configured.
- [x] Verify the **Access Review** appears active, allows reviewer decisions (**Approve** / **Deny**), and reflects expected membership/access behavior while **break-glass** accounts remain excluded and any related **Conditional Access** policy is staged in **Report-only** mode first before **On**.
- [x] Inspect **Microsoft Entra ID > Monitoring & health > Audit logs** (for entitlement management and access review events) and **Sign-in logs** (plus **Microsoft Sentinel** if connected).

> [!TIP]
> **Verification Tip:** Filter **Audit logs** by `Category = EntitlementManagement` and `Category = AccessReviews` right after approving a package or completing a review decision to verify all lifecycle events.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Access packages or Access reviews options are locked or unavailable</summary>
<br>

- Verify **Microsoft Entra ID Governance** (or required P2/Suite licensing) is active on the tenant and confirm your account holds **Identity Governance Administrator** or **Global Administrator** permissions.

</details>

<details>
<summary><strong>Issue 2:</strong> User does not see the access package or cannot submit a request</summary>
<br>

- Check the access package's policy scope (**Users in specific connected organizations**, **All users**, or **Selected users/groups**) and verify the policy is enabled and within its active date range.

</details>

<details>
<summary><strong>Issue 3:</strong> Administrator locked out during policy or governance testing</summary>
<br>

- Sign in using an excluded cloud-only **break-glass** account and revert restrictive policies to **Report-only** or adjust scope exclusions.

</details>

> [!WARNING]
> **Governance & Lockout Safeguard:** Configure expiration dates and review cycles deliberately before enabling auto-removal actions in production, keep cloud-only **break-glass** accounts excluded from restrictive policies, and test **Conditional Access** policies in **Report-only** mode first.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | **Entitlement management** catalog and **Access package** policy configuration | `![Entra Access Package Setup](./images/entra-access-package-setup.png)` |
| **Step 2** | Access package request/approval and **Access review** decision view | `![Entra Access Review](./images/entra-access-review-decision.png)` |
| **Validation** | **Entra Audit logs** showing entitlement management and access review events | `![Entra Governance Validation](./images/entra-governance-validation-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Combining **Entitlement Management** access packages with **Access Reviews** enforces time-bound **Least Privilege** and shifts access lifecycle accountability to resource owners and reviewers.
- **Key Takeaway 2:** Pairing governance workflows with **break-glass** exclusions, **Report-only** **Conditional Access** testing, and **Audit / Sentinel** logs makes access lifecycle management transparent and audit-ready.

---

## References

Microsoft Learn references.

- [What is entitlement management? - Microsoft Entra ID Governance](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview)
- [What are access reviews? - Microsoft Entra ID Governance](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)
- [Microsoft Entra ID Governance overview](https://learn.microsoft.com/en-us/entra/id-governance/identity-governance-overview)
