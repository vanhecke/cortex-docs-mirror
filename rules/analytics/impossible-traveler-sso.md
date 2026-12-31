# Impossible traveler - SSO
Sev: Low
Tactic: Credential Access (TA0006); Resource Development (TA0042)
Tech: Compromise Accounts (T1586); Brute Force: Password Guessing (T1110.001)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: 6 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/impossible-traveler-sso

## Description

User connected from several remote countries, at least one of which is not commonly used in the organization, within a short period of time. This may indicate the account is compromised.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

Check if the user routed their traffic via a VPN, or shared their credentials with a remote employee.

## Variations (fields that differ from the rule above)

### Impossible traveler - non-interactive SSO authentication
Sev: Informational

### Possible Impossible traveler via SSO
Sev: Informational

### SSO impossible traveler from a VPN or proxy
Sev: Informational
