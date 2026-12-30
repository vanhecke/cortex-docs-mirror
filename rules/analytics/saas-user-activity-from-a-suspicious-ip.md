# SaaS user activity from a suspicious IP

ID: analytics/saas-user-activity-from-a-suspicious-ip
Severity: Informational
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Command and Control (TA0011)
Data sources: Office 365 Audit
Modules: Identity Analytics, Email

SaaS audit activity routed through a rarely used organizational tunnel.

## Goal

Adversaries may gain initial access by using a compromised account, while using an anonymizing service to obfuscate their origin and bypass IP-based security controls.

## Response

Contact the user to verify this activity. If the activity is unverified, immediately disable the account, revoke all active sessions, and force a password reset. Block the source IP address at the firewall or in your conditional access policies. Investigate all subsequent actions by the user for signs of compromise, such as new email rules, data access, or persistence attempts. Hunt for other successful or failed sign-ins from the IP address and the tunnel operator across all users.

## Variation 1: Successful SaaS audit activity with suspicious characteristics

Name: Successful SaaS audit activity with suspicious characteristics
Severity: Low
