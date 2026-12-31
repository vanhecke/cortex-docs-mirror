# Member added to a Windows local security group
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/member-added-to-a-windows-local-security-group

## Description

A member was added to a Windows local security group.

## Attacker's goals

Privilege escalation using a valid account.

## Investigative actions

Check the user who added the account to the group and verify its activity.

## Variations (fields that differ from the rule above)

### User added to the Windows local Administrator group
Sev: Low

### Member added to the Windows local Administrator group
