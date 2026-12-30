# Suspicious SSO access from ASN

ID: analytics/suspicious-sso-access-from-asn
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

A suspicious SSO authentication was made by a user.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variation 1: Suspicious SSO access from ASN via a suspicious IP

Name: Suspicious SSO access from ASN via a suspicious IP
Severity: Low

## Variation 2: Google Workspace - Suspicious SSO access from ASN

Name: Google Workspace - Suspicious SSO access from ASN
