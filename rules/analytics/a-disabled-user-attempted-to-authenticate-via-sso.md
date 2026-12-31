# A disabled user attempted to authenticate via SSO
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: AzureAD; Azure SignIn Log; Idira; Duo; Google Workspace Authentication; Okta; OneLogin; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-disabled-user-attempted-to-authenticate-via-sso

## Description

A disabled user attempted to authenticate via SSO.

## Attacker's goals

Use an account that was possibly compromised in the past to gain access to the network.

## Investigative actions

Confirm that the activity is benign (e.g. the user returned from a long leave of absence). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory.

## Variations (fields that differ from the rule above)

### A disabled user attempted to authenticate via SSO from a suspicious IP
Sev: Low
