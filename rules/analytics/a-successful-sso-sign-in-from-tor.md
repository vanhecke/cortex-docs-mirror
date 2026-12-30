# A successful SSO sign-in from TOR

ID: analytics/a-successful-sso-sign-in-from-tor
Severity: High
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Command and Control (TA0011)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A successful sign-in from a TOR exit node.

## Goal

Gain initial access to organization and hiding itself.

## Response

Block all web traffic to and from public Tor entry and exit nodes. Search for additional logins from the same user around the alert timestamp.

## Variation 1: A successful SSO sign-in from TOR via Mobile Device

Name: A successful SSO sign-in from TOR via Mobile Device
Severity: Medium
