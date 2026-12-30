# Suspicious hidden user created

ID: analytics/suspicious-hidden-user-created
Severity: Medium
Type: analytics_bioc
MITRE: Create Account (T1136), Hide Artifacts: Hidden Users (T1564.002)
Tactics: Persistence (TA0003), Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user account was created with a name that mimics a machine account.

## Goal

Evasion using a valid account.

## Response

Check the user account created and verify its activity.
