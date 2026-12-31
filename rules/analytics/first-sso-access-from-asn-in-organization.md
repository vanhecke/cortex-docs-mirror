# First SSO access from ASN in organization
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-sso-access-from-asn-in-organization

## Description

An SSO authentication was made with a new ASN.

## Attacker's goals

[shared B0249]

## Investigative actions

Confirm that the activity is benign (e.g. the provider or location is allowed or a new user). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### First successful SSO access from ASN in the organization via a suspicious IP
Sev: Medium

### First SSO access from ASN in organization via a suspicious IP
Sev: Low

### First successful SSO access from ASN in the organization
