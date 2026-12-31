# A user was added to a Windows security group
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-was-added-to-a-windows-security-group

## Description

A user was added to a Windows security group.

## Attacker's goals

Privilege escalation using a valid account.

## Investigative actions

Check the user who added the account to the group and verify its activity.

## Variations (fields that differ from the rule above)

### User added a member to a Windows privileged group for the first time
Sev: Medium

**Description:**
A user was added to a Windows security privileged group.

### User added to a Windows privileged group
Sev: Low

**Description:**
A user was added to a Windows security privileged group.

### User removed from a Windows privileged group

**Description:**
A user was removed from a Windows security privileged group.

**Investigative actions:**
Check the user who removed the account from the group and verify its activity.

### A user was removed from a Windows security group

**Description:**
A user was removed from a Windows security group.

**Investigative actions:**
Check the user who removed the account from the group and verify its activity.
