---
description: >-
  Detect identity threats and assess user risk with Identity Analytics and ITDR
  in Cortex Cloud.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Identity analytics and ITDR

Cortex Cloud provides user and entity behavior analytics (UEBA) at two levels.

|                         | Identity Analytics                                                                     | ITDR add-on                                                                                                                                                       |
| ----------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Availability            | Included; enable it in Analytics settings                                              | Add-on license                                                                                                                                                    |
| Focus                   | Profiles users and flags anomalous behavior in analytics issues                        | Identity threat detection, risk management, and identity posture                                                                                                  |
| User context            | User profile, Active Directory groups, logins, hosts, and issues in the analytics view | **User Risk View**, **Risk Management dashboard**, and automated **Asset Roles**                                                                                  |
| Additional capabilities | —                                                                                      | Identity detection rules, Active Directory Security Posture Management (AD-SPM), Conditional Access Policy, LDAP protection, and response and remediation content |

### Enable Identity Analytics

1. Set up the Cloud Identity Engine.
2. Activate Analytics.
3. In **Settings** → **Configurations** → **Analytics**, enable **Identity Analytics**.

See [Identity Analytics](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/threat-management/analytics/identity-analytics) and Enable the Analytics Engine and Identity Analytics.

### ITDR

See [Identity Threat Detection and Response (ITDR)](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/threat-management/identity-threat-module-itdr).

### Data sources

Identity analytics uses data from identity providers (such as Microsoft Entra ID, Okta, and Ping Identity), Active Directory, endpoints, and network logs. Third-party UEBA alerts can also be ingested through integrations.
