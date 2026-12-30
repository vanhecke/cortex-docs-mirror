# User added to a group and removed

ID: analytics/user-added-to-a-group-and-removed
Severity: Informational
Type: analytics
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user was added to an Active Directory group and removed within a short period of time, which may be a sign of compromise.

## Goal

Elevate permissions and establish persistence.

## Response

Verify the activity with the performing user. Confirm that the group addition was not accidental. Check for any suspicious actions performed by the added user. Check for a possible compromise of the initiating user.

## Variation 1: Rare privileged group addition and removal

Name: Rare privileged group addition and removal
Severity: Medium
Description: A user was added to an Active Directory privileged group and removed within a short period of time, which may be a sign of compromise.

## Variation 2: User added to a privileged group and removed

Name: User added to a privileged group and removed
Severity: Low
Description: A user was added to an Active Directory privileged group and removed within a short period of time, which may be a sign of compromise.
