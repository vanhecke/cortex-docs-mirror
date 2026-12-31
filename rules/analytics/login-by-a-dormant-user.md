# Login by a dormant user
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/login-by-a-dormant-user

## Description

A dormant user logged on after having been unused for a month or longer. This may indicate the account is misused by an attacker.

## Attacker's goals

Use a compromised user account that has not been used for a long time and is therefore less likely to be noticed.

## Investigative actions

Confirm that the activity is benign (e.g. the user returned from a long leave of absence). See whether there are other abnormal actions done by the user (e.g. files\commands\other logins). Check whether you have issues with your Cloud Identity Engine failing to sync data from Active Directory.

## Variations (fields that differ from the rule above)

### Cached interactive login by a dormant user
