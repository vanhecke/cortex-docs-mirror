# SSO with new operating system
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: Okta; Azure SignIn Log; AzureAD; Duo
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sso-with-new-operating-system

## Description

A user successfully authenticated via SSO with a new operating system.

## Attacker's goals

Use a legitimate user and authenticate via an SSO service to gain access to the network.

## Investigative actions

Confirm that the activity is benign (e.g. the user has really moved to a new operating system). Follow actions and suspicious activities regarding the user.
