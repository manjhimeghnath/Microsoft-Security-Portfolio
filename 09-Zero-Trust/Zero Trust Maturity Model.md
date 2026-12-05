# Zero Trust Maturity Model

[![Zero Trust Maturity](https://img.shields.io/badge/Maturity%20Model-Traditional%20%7C%20Advanced%20%7C%20Optimal-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-assessment-overview)
[![IAM & Security](https://img.shields.io/badge/Focus-Identity%2C%20Access%20%26%20Governance-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)

---

## Overview

A **Zero Trust maturity model** tracks how an organization progresses from perimeter-based implicit trust toward continuous, risk-driven verification across identities, devices, data, apps, infrastructure, and networks.

> [!IMPORTANT]
> Maturity grows incrementally: start by enforcing strong identity and least privilege on high-value assets, then automate dynamic policy enforcement and continuous telemetry.

---

## Maturity Stages Comparison

| Pillar / Dimension | Traditional | Advanced | Optimal |
| :--- | :--- | :--- | :--- |
| **Identity & Access** | Basic passwords; static role assignments; limited or inconsistent MFA. | MFA enforced for most users/apps; risk-based sign-in rules; role reviews performed periodically. | Phishing-resistant MFA everywhere; continuous risk evaluation; automated Just-In-Time (JIT) and Just-Enough-Access (JEA) privileges. |
| **Devices** | Minimal endpoint visibility; unmanaged or unverified personal/remote devices allowed broad access. | Endpoint inventory and compliance checks enforced for key corporate apps; patching tracked regularly. | Real-time device health and posture signals integrated into access decisions; automated remediation and zero-touch policy enforcement. |
| **Applications** | Siloed on-premises and cloud apps; manual onboarding; coarse-grained access. | Centralized identity integration for core SaaS/apps; Conditional Access applied to priority workloads. | Universal policy enforcement across cloud, hybrid, and legacy apps; continuous session monitoring and automated anomaly response. |
| **Data** | Perimeter-focused file shares; ad-hoc sensitivity tagging; inconsistent encryption. | Sensitivity labels and classification in place for key data; encryption used in transit and at rest. | Automated data discovery and labeling; dynamic access and sharing controls tied to data sensitivity and user risk. |
| **Infrastructure** | Broad network/admin access to servers and VMs; manual configuration checks. | Role-based access on cloud/hybrid compute; baseline hardening and vulnerability scanning. | Ephemeral/least-privilege access; continuous posture management, micro-segmentation, and automated drift remediation. |
| **Networks** | Flat internal network with strong perimeter firewall; implicit trust once connected. | Network segmentation separating critical tiers; encrypted traffic across key segments. | Micro-segmentation and software-defined perimeters; end-to-end encryption and continuous flow telemetry. |
| **Visibility & Analytics** | Fragmented logs; manual incident investigation; reactive alerting. | Centralized logging and SIEM correlation; defined incident response playbooks. | Unified telemetry across all pillars; automated threat detection, risk scoring, and closed-loop response. |

---

## Progression Roadmap

```mermaid
flowchart LR
    T(["Traditional<br/>Static & Perimeter-Based"]) --> A(["Advanced<br/>Policy-Driven & Segmented"])
    A --> O(["Optimal<br/>Dynamic, Automated & Continuous"])

    style T fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    style A fill:#fff8e1,stroke:#ff8f00,stroke-width:2px,color:#e65100
    style O fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
```

> [!TIP]
> **Practical Rule of Thumb:** Do not wait for every pillar to reach *Optimal* before enforcing controls—prioritize **Identity**, **Devices**, and **high-risk administrative roles** first to cut attack surface quickly.
