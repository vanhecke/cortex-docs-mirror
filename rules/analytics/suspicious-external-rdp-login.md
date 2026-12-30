# Suspicious External RDP Login

ID: analytics/suspicious-external-rdp-login
Severity: Informational
Type: analytics_bioc
MITRE: External Remote Services (T1133)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent
Modules: Identity Analytics

An unusual successful RDP connection by a user from an external IP. This may be indicative of using stolen credentials or malicious activity.

## Goal

The attacker attempts to gain access to the accounts through RDP from an external source.

## Response

Identify the user performing RDP and check that it is authorized. Check whether this IP has a malicious reputation. Reset the user's password. Follow further actions done by the user.
