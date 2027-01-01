# First SSO access from ASN for user
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-sso-access-from-asn-for-user

## Description

A user successfully authenticated via SSO with a new ASN.

## Attacker's goals

[shared B0245]

## Investigative actions

Confirm that the activity is benign (e.g. the user has switched locations and providers). Verify if the ASN is an approved ASN to authenticate from. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### First SSO access from ASN for user - suspicious characteristics detected
Sev: Low

**Description:**
First SSO access from ASN for user that shows suspicious characteristics.
