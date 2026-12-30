# First connection from a country in organization

ID: analytics/first-connection-from-a-country-in-organization
Severity: Informational
Type: analytics_bioc
MITRE: Compromise Accounts (T1586), Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006), Resource Development (TA0042)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A user connected to an SSO service from an unusual country that no one from this organization has connected from before. This may indicate the account was compromised.

## Goal

Gain user-account credentials.

## Response

Check if the user is currently located in the aforementioned country, or routed its traffic there via a VPN.

## Variation 1: First successful SSO connection from a country in organization via a suspicious IP

Name: First successful SSO connection from a country in organization via a suspicious IP
Severity: Medium

## Variation 2: First connection from a country in organization via a suspicious IP

Name: First connection from a country in organization via a suspicious IP
Severity: Low

## Variation 3: First successful SSO connection from a country in organization

Name: First successful SSO connection from a country in organization
Description: A user successfully connected from an unusual country that no one from this organization has connected from before. This may indicate the account was compromised.
