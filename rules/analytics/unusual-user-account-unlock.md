# Unusual user account unlock

ID: analytics/unusual-user-account-unlock
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user unlocked an account. This user does not usually unlock user accounts.

## Goal

An attacker may unlock a user account to gain unauthorized access.

## Response

Investigate the associated authentication attempts and login failures (e.g. 4625, 4776 events). Check if the user is authorized to unlock accounts. Confirm that the user unlock was expected. Monitor services that may be running with a user's credentials, resulting in lockouts.

## Variation 1: Unusual sensitive user account unlock

Name: Unusual sensitive user account unlock
Severity: Low
Description: A user unlocked a sensitive account. This user does not usually unlock user accounts.
