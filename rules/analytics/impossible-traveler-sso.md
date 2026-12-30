# Impossible traveler - SSO

ID: analytics/impossible-traveler-sso
Severity: Low
Type: analytics
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

User connected from several remote countries, at least one of which is not commonly used in the organization, within a short period of time. This may indicate the account is compromised.

## Goal

Gain user-account credentials.

## Response

Check if the user routed their traffic via a VPN, or shared their credentials with a remote employee.

## Variation 1: Impossible traveler - non-interactive SSO authentication

Name: Impossible traveler - non-interactive SSO authentication
Severity: Informational

## Variation 2: Possible Impossible traveler via SSO

Name: Possible Impossible traveler via SSO
Severity: Informational

## Variation 3: SSO impossible traveler from a VPN or proxy

Name: SSO impossible traveler from a VPN or proxy
Severity: Informational
