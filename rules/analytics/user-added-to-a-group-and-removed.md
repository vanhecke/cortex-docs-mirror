# User added to a group and removed
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-added-to-a-group-and-removed

## Description

A user was added to an Active Directory group and removed within a short period of time, which may be a sign of compromise.

## Attacker's goals

Elevate permissions and establish persistence.

## Investigative actions

Verify the activity with the performing user. Confirm that the group addition was not accidental. Check for any suspicious actions performed by the added user. Check for a possible compromise of the initiating user.

## Variations (fields that differ from the rule above)

### Rare privileged group addition and removal
Sev: Medium

**Description:**
A user was added to an Active Directory privileged group and removed within a short period of time, which may be a sign of compromise.

### User added to a privileged group and removed
Sev: Low

**Description:**
A user was added to an Active Directory privileged group and removed within a short period of time, which may be a sign of compromise.
