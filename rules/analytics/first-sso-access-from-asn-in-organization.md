# First SSO access from ASN in organization

ID: analytics/first-sso-access-from-asn-in-organization
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: AzureAD, Azure SignIn Log, Idira, Duo, Google Workspace Authentication, Okta, OneLogin, PingOne
Modules: Identity Analytics

An SSO authentication was made with a new ASN.

## Goal

Use an account that was possibly compromised to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the provider or location is allowed or a new user). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variation 1: First successful SSO access from ASN in the organization via a suspicious IP

Name: First successful SSO access from ASN in the organization via a suspicious IP
Severity: Medium

## Variation 2: First SSO access from ASN in organization via a suspicious IP

Name: First SSO access from ASN in organization via a suspicious IP
Severity: Low

## Variation 3: First successful SSO access from ASN in the organization

Name: First successful SSO access from ASN in the organization
