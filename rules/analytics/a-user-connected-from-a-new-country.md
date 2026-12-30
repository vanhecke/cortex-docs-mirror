# A user connected from a new country

ID: analytics/a-user-connected-from-a-new-country
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A user connected from an unusual country that the user has not connected from before. This may indicate the account was compromised.

## Goal

Gain user-account credentials.

## Response

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN.

## Variation 1: A user connected from a new country via a suspicious IP

Name: A user connected from a new country via a suspicious IP
Severity: Low

## Variation 2: A user connected from a new country - suspicious characteristics detected

Name: A user connected from a new country - suspicious characteristics detected
Severity: Low
Description: The user connected from a country they have not accessed from previously, which may indicate potential account compromise due to unusual or suspicious characteristics.
