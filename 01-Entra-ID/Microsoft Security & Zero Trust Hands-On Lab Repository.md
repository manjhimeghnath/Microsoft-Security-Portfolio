#Lab:0 Microsoft Security & Zero Trust Hands-On Lab Repository

[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-Verify%20Explicitly%20%7C%20Least%20Privilege%20%7C%20Assume%20Breach-107C10?style=for-the-badge&logo=shield&logoColor=white)](https://www.microsoft.com/en-us/security/zero-trust)
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-Identity%20%26%20Governance-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra)
[![SC-300 / SC-100](https://img.shields.io/badge/Alignment-SC--300%20%7C%20SC--100-0F6CBD?style=for-the-badge)](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)

Standardized hands-on security labs across the Microsoft Security stack, built around **Zero Trust** (*Verify Explicitly*, *Use Least Privilege*, *Assume Breach*), **Report-only** policy staging before enforcement, mandatory **break-glass** emergency access exclusions, and end-to-end telemetry validation across **Microsoft Entra ID** logs and **Microsoft Sentinel**.

---

## Repository Directory Structure

```text
microsoft-security-labs/
├── README.md
├── docs/
│   └── Lab-Documentation-Template.md
├── 01-Entra-ID/
│   ├── 01-users-groups-devices/
│   ├── 02-dynamic-groups-administrative-units/
│   ├── 03-b2b-guest-identities/
│   ├── 04-enterprise-app-onboarding/
│   ├── 05-application-consent-governance/
│   ├── 06-passwordless-sspr-password-protection/
│   ├── 07-id-protection-risk-remediation/
│   ├── 08-hybrid-identity-sync/
│   ├── 09-custom-security-attributes-abac/
│   ├── 10-token-protection-session-controls/
│   ├── 11-workload-identities/
│   ├── 12-cross-tenant-access-settings/
│   ├── 13-pim-jit-role-activation/
│   ├── 14-entitlement-management-access-reviews/
│   ├── 15-conditional-access-baselines-break-glass/
│   ├── 16-terms-of-use-lifecycle-workflows/
│   ├── 17-authentication-methods-mfa/
│   ├── 18-agent-identity-governance/
│   ├── 19-security-baselines/
│   ├── 20-global-secure-access/
│   ├── 21-device-join-registration/
│   └── 22-jml-lifecycle-automation/
├── 02-Conditional-Access-and-PIM/
├── 03-Identity-Governance/
├── 04-Microsoft-Sentinel/
├── 05-Microsoft-Defender/
├── 06-Microsoft-Purview/
└── 07-Zero-Trust-Architecture/
