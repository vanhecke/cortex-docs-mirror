# Multiple user accounts were deleted
Sev: Informational
Tactic: Persistence (TA0003); Impact (TA0040)
Tech: Valid Accounts (T1078); Account Access Removal (T1531)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/multiple-user-accounts-were-deleted

## Description

A user deleted multiple user accounts.

## Attacker's goals

Persistence using a valid account.

## Investigative actions

Check the user who deleted the accounts and verify the activity.* Look into the recent activity of the deleted accounts and whether they were temporary or dormant.

## Variations (fields that differ from the rule above)

### A user deleted multiple users for the first time
Sev: Low
