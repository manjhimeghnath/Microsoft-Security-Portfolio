# Microsoft Entra Conditional Access Rollout Checklist

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Policy%20Rollout-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Conditional%20Access-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
[![Best Practices](https://img.shields.io/badge/Operations-Safe%20Deployment-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access)

---

## Overview

Use this checklist to plan, validate, and roll out **Microsoft Entra Conditional Access** policies safely without locking out administrators or disrupting business workflows.

> [!IMPORTANT]
> Never enable a new blocking or strict control policy directly in **On** mode across all users. Always stage through **Report-only** mode and phased cohorts.

---

## Phase 1: Planning & Prerequisites

- [ ] **Define the objective and target scope:** Map each policy to a clear security outcome (e.g., require MFA, enforce device compliance, block legacy auth) and identify target **Users/Groups**, **Target Resources (Apps)**, and **Conditions** (platforms, locations, risk levels).
- [ ] **Configure emergency access (break-glass) accounts:** Create at least two cloud-only emergency access accounts with strong, phishing-resistant credentials, monitor their sign-ins via alerts, and **exclude** them from Conditional Access policies.
- [ ] **Verify authentication methods and device readiness:** Confirm users have registered required MFA/passwordless methods and that **Microsoft Intune** / **Entra join** compliance states are accurate before enforcing device-based grant controls.
- [ ] **Define named locations:** Configure corporate/trusted IP ranges and restricted country/region named locations accurately so valid sign-ins are not misclassified.
- [ ] **Establish naming conventions:** Name policies clearly by purpose, audience, and state (e.g., `CA-01-AllUsers-RequireMFA-CloudApps`).
- [ ] **Exclude break-glass and service/workload identities as needed:** Document any required exclusions and review them periodically so exemptions do not become permanent blind spots.

---

## Phase 2: Testing in Report-Only Mode

- [ ] **Deploy policy in `Report-only` state:** Save the policy with **Enable policy** set to **Report-only** so Microsoft Entra evaluates the policy on real sign-ins without blocking or challenging users.
- [ ] **Review Conditional Access sign-in logs:** In **Microsoft Entra ID > Monitoring & health > Sign-in logs**, filter by **Conditional Access: Report-only** to inspect `Not Applied`, `Success`, and `Failure` outcomes.
- [ ] **Identify potential impacts and edge cases:** Check which users, apps, legacy protocols, or unmanaged devices would be blocked or prompted under the policy.
- [ ] **Adjust filters and exclusions:** Refine target groups, cloud apps, device platforms, or named locations to resolve false positives before moving to enforcement.
- [ ] **Run a pilot cohort in `On` mode:** Enable the policy for a small pilot group (e.g., IT/security team or a single test group) and validate real user sign-in and session behavior.
- [ ] **Verify telemetry and alerts:** Confirm sign-in and audit logs flow properly to **Microsoft Sentinel** or your log analytics workspace.

---

## Phase 3: Phased Rollout & Enforcement

- [ ] **Roll out in waves:** Expand policy scope from pilot users to broader departments or geographic waves rather than all users at once.
- [ ] **Switch from `Report-only` to `On` per wave:** Enable enforcement only after each wave's report-only data and pilot feedback look clean.
- [ ] **Monitor helpdesk tickets and sign-in failures:** Track authentication errors, MFA prompts, and device compliance failures closely during the first 24–72 hours after each wave.
- [ ] **Enforce session controls carefully:** Validate **Sign-in frequency**, **Continuous Access Evaluation (CAE)**, and **App Enforced Restrictions** so session lifetimes match security and usability goals.
- [ ] **Document and version policies:** Record policy IDs, scope, exceptions, and rollout dates in your repository or change log.
- [ ] **Schedule ongoing governance reviews:** Periodically audit policy effectiveness, review exclusion lists, and retire obsolete or overlapping policies.

---

## Rollout Lifecycle

```mermaid
flowchart LR
    P1(["📋 1. Plan & Scope<br/>Break-Glass & Signals"]) --> P2(["🧪 2. Report-Only Mode<br/>Log Analysis & Pilot"])
    P2 --> P3(["🚀 3. Phased Rollout<br/>Waves & Monitoring"])
    P3 --> P4(["🔄 4. Ongoing Review<br/>Audit & Tune"])

    style P1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style P2 fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style P3 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style P4 fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
```

> [!TIP]
> **Rollback Readiness:** Keep a clear rollback plan for every wave—if a policy causes unexpected access issues, switch it back to **Report-only** or adjust the affected exclusion group immediately while investigating the root cause.
