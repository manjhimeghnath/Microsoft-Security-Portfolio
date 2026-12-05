# Lab: Microsoft Entra Identity Governance (Entitlement Management & Access Reviews)

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Least%20Privilege%20%26%20Lifecycle-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID Governance](https://img.shields.io/badge/Microsoft%20Entra-Identity%20Governance-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/id-governance/overview)
[![Lab Status](https://img.shields.io/badge/Lab%20Status-Ready%20for%20Execution-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview)

---

## Lab Name & Objective

**Lab Name:** Microsoft Entra Identity Governance (Entitlement Management & Access Reviews)  
**Objective:** Demonstrate how to govern identity access across its lifecycle in **Microsoft Entra Identity Governance** by setting up **Entitlement Management** (catalogs, resource roles, and access packages) alongside **Access Reviews** so users receive time-bound, approved access to resources and access is periodically recertified or revoked.

> [!NOTE]
> **Lab Focus:** Automating access requests, approvals, expiration, and periodic recertification in **Microsoft Entra ID** to enforce *Use Least Privilege* across users, groups, and applications.

---

## Business Requirement

Over time, users accumulate stale permissions across groups, cloud apps, and roles due to role changes, project completions, or manual provisioning—creating privilege creep and compliance gaps. Customers need **Microsoft Entra Identity Governance** to standardize self-service or manager-approved access packages, enforce automatic expiration dates, and run recurring access reviews so only authorized identities retain access.

> [!IMPORTANT]
> **Customer Value:** Prevents standing/stale access, streamlines access provisioning with clear approval workflows, and provides auditable lifecycle and review records for **Microsoft Entra Audit Logs** and **Microsoft Sentinel**.

---

## Prerequisites

- [x] **Azure Account** — Active tenant/subscription environment used for identity governance testing.
- [x] **Microsoft Entra ID** — Tenant with **Microsoft Entra ID Governance** (or **Entra ID P2** for core access reviews/PIM) licensing enabled.
- [x] **Administrator Access** — **Identity Governance Administrator**, **Catalog Owner**, or **Global Administrator** permissions, plus test requester, approver, and reviewer accounts.

---

## Architecture

A requester submits an access request through **My Access** for an **Access Package** scoped within a **Catalog** in **Microsoft Entra Identity Governance**. The request passes through configured **Approval** and **Policy** rules, provisions membership/access to underlying **Groups / Applications / Roles** with a defined expiration policy, and feeds **Access Reviews** and **Entra Audit Logs / Microsoft Sentinel** for ongoing recertification and compliance tracking.

```mermaid
flowchart LR
    Requester(["👤 Requester<br/>(My Access)"]) --> Package{"📦 Access Package<br/>& Governance Policy"}
    Package --> Approver["✅ Approver<br/>(Manager / Sponsor)"]
    Approver -->|"Approved"| Resources(["🔑 Governed Resources<br/>Groups / Apps / Roles"])
    Resources --> Reviews(["🔍 Access Reviews<br/>Periodic Recertification"])
    Reviews -->|"Denied / Expired"| Revoke(["🛑 Access Revoked"])
    Package --> Logs(["📊 Audit Logs & Sentinel"])
    Reviews --> Logs

    style Requester fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Package fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Approver fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Resources fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Reviews fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Revoke fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Logs fill:#eceff1,stroke:#455a64,stroke-width:2px,color:#263238
```

---

## Implementation Steps

### 1. Create a Catalog & Add Governed Resources
1. Sign in to the **Microsoft Entra admin center** as an **Identity Governance Administrator** or **Global Administrator**.
2. Navigate to **Identity Governance > Entitlement management > Catalogs** and click **+ New catalog**.
3. Name the catalog (for example, `Lab-Security-Catalog`), provide a description, and create it.
4. Open the catalog and add resources such as a security group or enterprise application along with the corresponding resource role (**Member** or **User**).

### 2. Create an Access Package & Lifecycle Policy
1. In the catalog, go to **Access packages** and click **+ New access package**.
2. Select the resource role(s) added in Step 1 and configure an **Assignment policy** (requester scope, approval requirement, and **Expiration** duration in days).
3. Review and create the access package, then copy or note the **My Access** portal link for testing.

### 3. Configure an Access Review for Recertification
1. Navigate to **Identity Governance > Access reviews** and click **+ New access review**.
2. Choose the target scope (such as the governed group or access package assignments) and assign **Reviewers** (for example, resource owners, business reviewers, or self-review as appropriate).
3. Configure review recurrence, duration, and completion settings (such as auto-apply results to remove access on **Deny**), then start the review.

---

## Validation

How to verify success.

- [x] Confirm a test requester can view and request the **Access Package** in **My Access**, and the designated approver can approve or deny the request.
- [x] Verify approved users gain access to the underlying group/app resource and see the assignment expiration date in **My Access**.
- [x] Confirm reviewers can submit **Approve** or **Deny** decisions in **Access reviews** and inspect **Microsoft Entra ID > Monitoring & health > Audit logs** for entitlement and access review events.

> [!TIP]
> **Verification Tip:** Check both the **Assignments** tab inside the access package and **Entra Audit logs** after approval and review actions to confirm role provisioning and revocation behaviors match your policy.

---

## Troubleshooting

Common issues encountered.

<details>
<summary><strong>Issue 1:</strong> Access package does not appear in the user's My Access portal</summary>
<br>

- Verify the user is included in the **Users who can request access** policy scope and that the policy is enabled.
- Confirm the access package belongs to a valid catalog and has no conflicting assignment restrictions.

</details>

<details>
<summary><strong>Issue 2:</strong> Approval notification or access review decision does not apply changes</summary>
<br>

- Check that the assigned **Approver** or **Reviewer** account is active and has permissions to act on the request or review.
- Verify **Apply results to resource** / automatic revocation settings and inspect **Audit logs** for any provisioning or permission errors.

</details>

<details>
<summary><strong>Issue 3:</strong> Governance features or policies are unavailable</summary>
<br>

- Confirm **Microsoft Entra ID Governance** (or required P2/Governance) licenses are assigned to the tenant and test identities, and that your admin role has sufficient scope.

</details>

> [!WARNING]
> **Avoid Accidental Revocations:** Test access review **Auto apply results** behavior on a non-production test group first so active production users or critical access are not unexpectedly removed.

---

## Screenshots

Add screenshots here.

| Step / View | Description | Screenshot |
| :--- | :--- | :--- |
| **Step 1** | Catalog creation and resource/role selection in Entitlement Management | `![Entitlement Catalog](./images/ig-catalog-resources.png)` |
| **Step 2** | Access package policy with approval and expiration settings | `![Access Package Policy](./images/ig-access-package.png)` |
| **Validation** | Access review decisions and Entra Audit Logs showing lifecycle events | `![Access Review Validation](./images/ig-access-review-logs.png)` |

---

## Lessons Learned

Document key learnings.

- **Key Takeaway 1:** Bundling resources into **Access Packages** with built-in expiration dates prevents long-lived, forgotten permissions across teams and projects.
- **Key Takeaway 2:** Pairing **Entitlement Management** with recurring **Access Reviews** and **Audit Logs** creates continuous lifecycle accountability rather than one-time access grants.

---

## References

Microsoft Learn references.

- [What is Microsoft Entra ID governance?](https://learn.microsoft.com/en-us/entra/id-governance/overview)
- [What is entitlement management in Microsoft Entra ID governance?](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview)
- [What are Microsoft Entra access reviews?](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview)
