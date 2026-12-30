# Rare SSH Session

ID: analytics/rare-ssh-session
Severity: Low
Type: analytics_bioc
MITRE: Remote Services (T1021)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent

Secure Shell (SSH) provides a secure means of remote administration. Attackers can use valid SSH credentials and keys to remotely connect to endpoints running the SSH service.

## Goal

Secure Shell (SSH) provides a secure means of remote administration. Attackers can use valid SSH credentials and keys to remotely connect to endpoints running the SSH service.

## Response

Verify that the process is allowed in the organization. Check if the user should access the destination and whether the session was successful or not.
