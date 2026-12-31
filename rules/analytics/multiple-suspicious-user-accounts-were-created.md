# Multiple suspicious user accounts were created
Sev: Low
Tactic: Persistence (TA0003)
Tech: Create Account (T1136)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-suspicious-user-accounts-were-created

## Description

A user was observed creating multiple rare user accounts.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the user who created the accounts and verify the activity.
