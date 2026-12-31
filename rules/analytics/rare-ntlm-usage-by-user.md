# Rare NTLM Usage by User
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material (T1550)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-ntlm-usage-by-user

## Description

Rare authentication by user account to host via NTLM. The user has not authenticated with NTLM in the past 30 days. This may be indicative of downgrade attacks from Kerberos to NTLM.

## Attacker's goals

The attacker is attempting to move laterally within a compromised network.

## Investigative actions

Verify any successful authentication for the user account referenced by the alert, as these can indicate the attacker managed to use the stolen credentials.
