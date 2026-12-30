# Identity analytics and ITDR

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Detection engineering and threat intelligence > Identity analytics and ITDR
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/detection-engineering-and-threat-intelligence/identity-analytics-and-itdr
Products: cortex-xsiam
Summary: Learn how Cortex XSIAM Identity Analytics and ITDR detect identity threats and assess user risk.
Cortex XSIAM provides user and entity behavior analytics (UEBA) at two levels.

|  | Identity Analytics | ITDR add-on |
| --- | --- | --- |
| Availability | Included; enable it in Analytics settings | Add-on license |
| Focus | Profiles users and flags anomalous behavior in analytics issues | Identity threat detection, risk management, and identity posture |
| User context | User profile, Active Directory groups, logins, hosts, and issues in the analytics view | **User Risk View**, **Risk Management dashboard**, and automated **Asset Roles** |
| Additional capabilities | — | Identity detection rules, Active Directory Security Posture Management (AD-SPM), Conditional Access Policy, LDAP protection, and response and remediation content |

### Enable Identity Analytics

1. Set up the Cloud Identity Engine.
2. Activate Analytics.
3. In **Settings** → **Configurations** → **Analytics**, enable **Identity Analytics**.

See [Identity Analytics](../../detect-investigate-and-respond-to-threats/threat-management/analytics/identity-analytics.md) and [Enable the Analytics Engine and Identity Analytics](../../onboard-cortex-xsiam/deployment-steps/cortex-xsiam-analytics/enable-the-analytics-engine-and-identity-analytics.md).

### ITDR

See [Identity Threat Detection and Response (ITDR)](../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr.md).

> **Note:** Use Autonomous playbooks for ITDR, Active Directory, and SSO Cortex Analytics issues.

### Data sources

Identity analytics uses data from identity providers (such as Microsoft Entra ID, Okta, and Ping Identity), Active Directory, endpoints, and network logs. Third-party UEBA alerts can also be ingested through integrations.
