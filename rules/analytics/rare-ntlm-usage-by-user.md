# Rare NTLM Usage by User

ID: analytics/rare-ntlm-usage-by-user
Severity: Informational
Type: analytics_bioc
MITRE: Use Alternate Authentication Material (T1550)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent
Modules: Identity Analytics

Rare authentication by user account to host via NTLM. The user has not authenticated with NTLM in the past 30 days. This may be indicative of downgrade attacks from Kerberos to NTLM.

## Goal

The attacker is attempting to move laterally within a compromised network.

## Response

Verify any successful authentication for the user account referenced by the alert, as these can indicate the attacker managed to use the stolen credentials.
