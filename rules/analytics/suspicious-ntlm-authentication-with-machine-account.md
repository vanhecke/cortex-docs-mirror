# Suspicious NTLM authentication with machine account
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Forced Authentication (T1187)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-ntlm-authentication-with-machine-account

## Description

A suspicious NTLM authentication attempt was made by a machine account.

## Attacker's goals

An attacker aims to exploit authentication protocols to steal credentials and enable lateral movement within the network.

## Investigative actions

Identify the source and target users and hosts involved in the NTLM authentication attempt. Monitor the users associated with the authentication for any further suspicious activities or unauthorized actions. Look for earlier connections to the source which may cause it to initiate the session. Investigate the root cause of the behavior and determine if it can be mitigated or blocked in the future.

## Variations (fields that differ from the rule above)

### Rare and sensitive NTLM authentication with machine account
Sev: Low

**Description:**
A rare and sensitive NTLM authentication attempt was made by a machine account.

**Investigative actions:**
Check for signs of data exfiltration from any internet-facing destination server. Identify the source and target users and hosts involved in the NTLM authentication attempt. Monitor the users associated with the authentication for any further suspicious activities or unauthorized actions. Look for earlier connections to the source which may cause it to initiate the session. Investigate the root cause of the behavior and determine if it can be mitigated or blocked in the future.
