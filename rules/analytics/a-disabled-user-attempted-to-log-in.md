# A disabled user attempted to log in
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-disabled-user-attempted-to-log-in

## Description

A disabled user attempted to log in.

## Attacker's goals

Use an account that was possibly compromised in the past to gain access to the network.

## Investigative actions

Confirm that the activity is benign (e.g. the user was recently enabled by an authorized entity). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory. Monitor services that may be running with a disabled user's credentials.

## Variations (fields that differ from the rule above)

### Cached interactive login attempt by a disabled user
