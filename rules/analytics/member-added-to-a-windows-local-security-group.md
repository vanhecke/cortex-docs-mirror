# Member added to a Windows local security group

ID: analytics/member-added-to-a-windows-local-security-group
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A member was added to a Windows local security group.

## Goal

Privilege escalation using a valid account.

## Response

Check the user who added the account to the group and verify its activity.

## Variation 1: User added to the Windows local Administrator group

Name: User added to the Windows local Administrator group
Severity: Low

## Variation 2: Member added to the Windows local Administrator group

Name: Member added to the Windows local Administrator group
