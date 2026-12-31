# SSO with abnormal user agent
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: Okta; AzureAD; Azure SignIn Log; Duo; PingOne
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sso-with-abnormal-user-agent

## Description

A user successfully authenticated via SSO with an abnormal user agent.

## Attacker's goals

Use a legitimate user and authenticate via an SSO service to gain access to the network.

## Investigative actions

Confirm that the activity is benign (e.g. the user has really moved to a new user agent app). Follow actions and suspicious activities regarding the user.

## Variations (fields that differ from the rule above)

### SSO with an offensive user agent
Sev: Low

**Description:**
A user successfully authenticated via SSO with an offensive user agent.
