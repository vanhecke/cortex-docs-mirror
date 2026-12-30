# Remote account enumeration

ID: analytics/remote-account-enumeration
Severity: Informational
Type: analytics
MITRE: Account Discovery (T1087), Brute Force (T1110)
Tactics: Discovery (TA0007), Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

Multiple non-existing accounts failed to remotely log in to a host in a short period of time. This may indicate an attacker is trying to remotely enumerate accounts.

## Goal

Discover valid accounts to gain credentials.

## Response

Check if the login attempts were part of a legitimate misunderstanding of the system or part of an attack.

## Variation 1: Suspicious Remote domain account enumeration

Name: Suspicious Remote domain account enumeration
Severity: Medium

## Variation 2: Remote account enumeration on domain accounts

Name: Remote account enumeration on domain accounts
Severity: Low
