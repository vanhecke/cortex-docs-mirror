# Suspicious domain user account creation

ID: analytics/suspicious-domain-user-account-creation
Severity: Informational
Type: analytics_bioc
MITRE: Create Account: Domain Account (T1136.002)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user was observed creating a rare domain account.

## Goal

Persistence using a valid account.

## Response

Check the user who created the account and verify its activity.
