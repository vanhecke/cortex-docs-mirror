# User attempted to connect from a suspicious country

ID: analytics/user-attempted-to-connect-from-a-suspicious-country
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A user connected from an unusual country. This may indicate the account was compromised.

## Goal

Gain user-account credentials.

## Response

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN.

## Variation 1: User attempted to connect from a suspicious country via a suspicious IP

Name: User attempted to connect from a suspicious country via a suspicious IP
Severity: Low

## Variation 2: User successfully connected from a suspicious country

Name: User successfully connected from a suspicious country
Severity: Low
Description: A user successfully connected from an unusual country. This may indicate the account was compromised.
