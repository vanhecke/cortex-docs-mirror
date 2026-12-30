# A browser was opened in private mode

ID: analytics/a-browser-was-opened-in-private-mode
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Hide Artifacts (T1564)
Tactics: Stealth (TA0005), Defense Impairment (TA0112)
Data sources: XDR Agent
Modules: Identity Threat Module

A browser was opened in private mode, which may indicate an attempt to cover tracks.

## Goal

A browser was opened in private mode. Users might use private mode if they wish to stay anonymous online or hide their search and browsing history.

## Response

Check for any other suspicious activity related to the host and the user involved in the alert.
