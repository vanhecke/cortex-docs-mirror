# Rare machine account creation

ID: analytics/rare-machine-account-creation
Severity: Informational
Type: analytics_bioc
MITRE: Create Account (T1136)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A user was observed creating a machine account for the first time.

## Goal

Persistence using a valid account.

## Response

Verify the activity of the user who created the account. Follow actions performed by the new machine account.
