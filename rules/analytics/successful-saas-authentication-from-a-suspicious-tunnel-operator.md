# Successful SaaS Authentication from a suspicious tunnel operator

ID: analytics/successful-saas-authentication-from-a-suspicious-tunnel-operator
Severity: Informational
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Command and Control (TA0011)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Threat Module, SaaS Threat Detection

Successful authentication from a potentially risky tunnel.

## Goal

Gain initial access using a compromised account, while using an anonymizing service to obfuscate their origin and bypass IP-based security controls.

## Response

Contact the user to verify this authentication. If the activity is unverified, immediately disable the account, revoke all active sessions, and force a password reset. Block the source IP address at the firewall or in your conditional access policies. Investigate all subsequent actions by the user for signs of compromise, such as new email rules, data access, or persistence attempts. Hunt for other successful or failed authentications from the IP address and the tunnel operator across all users.

## Variation 1: Successful SaaS authentication from a suspicious tunnel operator with high-risk characteristics

Name: Successful SaaS authentication from a suspicious tunnel operator with high-risk characteristics
Severity: Low
