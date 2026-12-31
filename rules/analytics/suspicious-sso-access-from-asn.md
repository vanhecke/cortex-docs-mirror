# Suspicious SSO access from ASN
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-sso-access-from-asn

## Description

A suspicious SSO authentication was made by a user.

## Attacker's goals

[shared B0249]

## Investigative actions

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### Suspicious SSO access from ASN via a suspicious IP
Sev: Low

### Google Workspace - Suspicious SSO access from ASN
