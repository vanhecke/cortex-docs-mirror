# SSO with abnormal operating system

ID: analytics/sso-with-abnormal-operating-system
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Okta, OneLogin, PingOne
Modules: Identity Analytics

A user successfully authenticated via SSO with an abnormal operating system.

## Goal

Use a legitimate user and authenticate via an SSO service to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has really moved to a new operating system). Follow actions and suspicious activities regarding the user.
