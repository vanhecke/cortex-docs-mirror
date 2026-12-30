# Failed Login For a Long Username With Special Characters

ID: analytics/failed-login-for-a-long-username-with-special-characters
Severity: Informational
Type: analytics_bioc
MITRE: Exploit Public-Facing Application (T1190)
Tactics: Initial Access (TA0001)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

A long username containing special characters failed to log in to the domain.

## Goal

An attacker is trying to get code execution on internet-facing assets through command injection.

## Response

Check the host and/or user triggering these failed attempts: Is the host running internet-facing services? Are we looking at sanction vulnerability scanning?
