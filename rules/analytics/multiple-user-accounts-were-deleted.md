# Multiple user accounts were deleted

ID: analytics/multiple-user-accounts-were-deleted
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078), Account Access Removal (T1531)
Tactics: Persistence (TA0003), Impact (TA0040)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user deleted multiple user accounts.

## Goal

Persistence using a valid account.

## Response

Check the user who deleted the accounts and verify the activity.* Look into the recent activity of the deleted accounts and whether they were temporary or dormant.

## Variation 1: A user deleted multiple users for the first time

Name: A user deleted multiple users for the first time
Severity: Low
