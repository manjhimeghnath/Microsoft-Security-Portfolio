# What is Zero Trust?

[![Zero Trust](https://img.shields.io/badge/Framework-Zero%20Trust-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Security](https://img.shields.io/badge/Architecture-Microsoft%20Zero%20Trust-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/security/zero-trust/)
[![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity%20%26%20IAM-0F6CBD?style=for-the-badge)](https://www.microsoft.com/en-us/security)

---

## Overview

**Zero Trust** is a modern cybersecurity framework.

> [!IMPORTANT]
> The core principle is: **"Never Trust, Always Verify."**

---

## Traditional Security Approach

Traditional models trust users inside the network. This approach no longer works in cloud environments.

```mermaid
flowchart LR
    Perimeter(["Corporate Firewall / Perimeter"]) --> Inside["Trusted Internal Network"]
    Inside --> BroadAccess["Broad Implicit Access to Apps & Data"]

    style Perimeter fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style Inside fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style BroadAccess fill:#fce4ec,stroke:#ad1457,stroke-width:2px,color:#880e4f
```

> [!WARNING]
> **Why It Fails Today:** Hybrid work, SaaS, and cloud-native workloads dissolve the traditional network boundary. Once inside, implicit trust lets lateral movement go unchecked.

---

## Zero Trust Principles

| Principle | Core Rule | Operational Focus |
| :--- | :--- | :--- |
| **Verify Explicitly** | Authenticate and authorize every request. | Evaluate identity, location, device health, service/workload, data classification, and anomalies on every access attempt. |
| **Use Least Privilege** | Provide only the required permissions. | Apply Just-In-Time (JIT) and Just-Enough-Access (JEA) controls, risk-based policies, and data protection. |
| **Assume Breach** | Operate as if an attacker already exists. | Minimize blast radius via end-to-end encryption, micro-segmentation, continuous verification, and threat analytics. |

---

## Microsoft Zero Trust Pillars

```mermaid
flowchart TD
    ZT(["Zero Trust Architecture"]) --> Identity["Identity"]
    ZT --> Devices["Devices"]
    ZT --> Applications["Applications"]
    ZT --> Data["Data"]
    ZT --> Infrastructure["Infrastructure"]
    ZT --> Networks["Networks"]

    style ZT fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style Identity fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style Devices fill:#e0f7fa,stroke:#00838f,stroke-width:2px,color:#004d40
    style Applications fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c
    style Data fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style Infrastructure fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92
    style Networks fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
```

* **Identity** — Verify every user, service, and machine identity with strong authentication and policy enforcement.
* **Devices** — Assess device compliance, health posture, and signal telemetry before granting access.
* **Applications** — Discover shadow IT, control app access, and enforce session policies across cloud and on-premises apps.
* **Data** — Classify, label, encrypt, and restrict access based on sensitivity rather than network location.
* **Infrastructure** — Harden compute, containers, and cloud resources with least privilege and posture management.
* **Networks** — Segment networks, enforce micro-perimeters, and encrypt traffic end-to-end.

---

## Benefits

- [x] **Reduced risk** — Limits lateral movement and unauthorized access across hybrid and cloud environments.
- [x] **Improved visibility** — Surfaces real-time signals across identities, endpoints, apps, and network flows.
- [x] **Better compliance** — Enforces auditable access policies and data protection controls.
- [x] **Stronger security posture** — Replaces static implicit trust with continuous verification.

---

## Summary

> [!TIP]
> **Zero Trust is a security strategy, not a security product.**

`Never Trust, Always Verify` • `Verify Explicitly` • `Use Least Privilege` • `Assume Breach`
