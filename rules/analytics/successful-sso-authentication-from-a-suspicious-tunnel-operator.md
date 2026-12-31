# Successful SSO authentication from a suspicious tunnel operator
Sev: Informational
Tactic: Initial Access (TA0001); Command and Control (TA0011)
Tech: Proxy: Multi-hop Proxy (T1090.003); Valid Accounts (T1078)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Threat Module
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/successful-sso-authentication-from-a-suspicious-tunnel-operator

## Description

A successful authentication was seen using a tunnel operator with suspicious characteristics.

## Attacker's goals

Gain initial access using a compromised account, while using an anonymizing service to obfuscate their origin and bypass IP-based security controls.

## Investigative actions

Contact the user to verify this authentication. If the activity is unverified, immediately disable the account, revoke all active sessions, and force a password reset. Block the source IP address at the firewall or in your conditional access policies. Investigate all subsequent actions by the user for signs of compromise, such as new email rules, data access, or persistence attempts. Hunt for other successful or failed authentications from the IP address and the tunnel operator across all users.

## Variations (fields that differ from the rule above)

### Successful SSO sign-in from a suspicious tunnel operator with high-risk characteristics
Sev: Low
