# First SSO access from ASN for user

ID: analytics/first-sso-access-from-asn-for-user
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A user successfully authenticated via SSO with a new ASN.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variation 1: First SSO access from ASN for user - suspicious characteristics detected

Name: First SSO access from ASN for user - suspicious characteristics detected
Severity: Low
Description: First SSO access from ASN for user that shows suspicious characteristics.
