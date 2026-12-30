# Interactive local account enumeration

ID: analytics/interactive-local-account-enumeration
Severity: Low
Type: analytics
MITRE: Account Discovery (T1087), Brute Force (T1110)
Tactics: Discovery (TA0007), Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

Multiple non-existing accounts attempted interactive local logins to a host within a short period. This may indicate that an attacker has physical access to the host and is trying to enumerate accounts.

## Goal

Discover valid accounts to gain credentials.

## Response

Check if the login attempts were part of a legitimate misunderstanding of the system or part of an attack.
