# SSO with abnormal user agent

ID: analytics/sso-with-abnormal-user-agent
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: Okta, AzureAD, Azure SignIn Log, Duo, PingOne
Modules: Identity Analytics

A user successfully authenticated via SSO with an abnormal user agent.

## Goal

Use a legitimate user and authenticate via an SSO service to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has really moved to a new user agent app). Follow actions and suspicious activities regarding the user.

## Variation 1: SSO with an offensive user agent

Name: SSO with an offensive user agent
Severity: Low
Description: A user successfully authenticated via SSO with an offensive user agent.
