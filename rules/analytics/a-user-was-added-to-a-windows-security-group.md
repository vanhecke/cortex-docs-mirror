# A user was added to a Windows security group

ID: analytics/a-user-was-added-to-a-windows-security-group
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user was added to a Windows security group.

## Goal

Privilege escalation using a valid account.

## Response

Check the user who added the account to the group and verify its activity.

## Variation 1: User added a member to a Windows privileged group for the first time

Name: User added a member to a Windows privileged group for the first time
Severity: Medium
Description: A user was added to a Windows security privileged group.

## Variation 2: User added to a Windows privileged group

Name: User added to a Windows privileged group
Severity: Low
Description: A user was added to a Windows security privileged group.

## Variation 3: User removed from a Windows privileged group

Name: User removed from a Windows privileged group
Description: A user was removed from a Windows security privileged group.
Response: Check the user who removed the account from the group and verify its activity.

## Variation 4: A user was removed from a Windows security group

Name: A user was removed from a Windows security group
Description: A user was removed from a Windows security group.
Response: Check the user who removed the account from the group and verify its activity.
