# Rare NTLM Access By User To Host
Sev: Informational
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material (T1550)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-ntlm-access-by-user-to-host

## Description

An unusual NTLM authentication attempt by a user to a host. This may indicate the use of stolen credentials or access tokens to access restricted hosts.

## Attacker's goals

The attacker may be attempting lateral movement within a compromised network.

## Investigative actions

Verify any successful authentication for the user account referenced by the alert, as this could indicate the attacker has used stolen credentials.
