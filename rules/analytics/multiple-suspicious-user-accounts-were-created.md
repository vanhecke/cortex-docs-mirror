# Multiple suspicious user accounts were created

ID: analytics/multiple-suspicious-user-accounts-were-created
Severity: Low
Type: analytics
MITRE: Create Account (T1136)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user was observed creating multiple rare user accounts.

## Goal

Persistence using a valid account.

## Response

Check the user who created the accounts and verify the activity.
