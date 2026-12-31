# Unusual user account unlock
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-user-account-unlock

## Description

A user unlocked an account. This user does not usually unlock user accounts.

## Attacker's goals

An attacker may unlock a user account to gain unauthorized access.

## Investigative actions

Investigate the associated authentication attempts and login failures (e.g. 4625, 4776 events). Check if the user is authorized to unlock accounts. Confirm that the user unlock was expected. Monitor services that may be running with a user's credentials, resulting in lockouts.

## Variations (fields that differ from the rule above)

### Unusual sensitive user account unlock
Sev: Low

**Description:**
A user unlocked a sensitive account. This user does not usually unlock user accounts.
