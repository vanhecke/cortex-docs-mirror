# A disabled user attempted to authenticate via SSO

ID: analytics/a-disabled-user-attempted-to-authenticate-via-sso
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A disabled user attempted to authenticate via SSO.

## Goal

Use an account that was possibly compromised in the past to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user returned from a long leave of absence). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory.

## Variation 1: A disabled user attempted to authenticate via SSO from a suspicious IP

Name: A disabled user attempted to authenticate via SSO from a suspicious IP
Severity: Low
