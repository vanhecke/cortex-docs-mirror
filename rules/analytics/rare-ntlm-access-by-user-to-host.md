# Rare NTLM Access By User To Host

ID: analytics/rare-ntlm-access-by-user-to-host
Severity: Informational
Type: analytics_bioc
MITRE: Use Alternate Authentication Material (T1550)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent
Modules: Identity Analytics

An unusual NTLM authentication attempt by a user to a host. This may indicate the use of stolen credentials or access tokens to access restricted hosts.

## Goal

The attacker may be attempting lateral movement within a compromised network.

## Response

Verify any successful authentication for the user account referenced by the alert, as this could indicate the attacker has used stolen credentials.
