# A disabled user attempted to log in

ID: analytics/a-disabled-user-attempted-to-log-in
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent
Modules: Identity Analytics

A disabled user attempted to log in.

## Goal

Use an account that was possibly compromised in the past to gain access to the network.

## Response

Confirm that the activity is benign (e.g. the user was recently enabled by an authorized entity). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory. Monitor services that may be running with a disabled user's credentials.

## Variation 1: Cached interactive login attempt by a disabled user

Name: Cached interactive login attempt by a disabled user
