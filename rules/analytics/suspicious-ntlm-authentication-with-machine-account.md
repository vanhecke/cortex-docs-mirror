# Suspicious NTLM authentication with machine account

ID: analytics/suspicious-ntlm-authentication-with-machine-account
Severity: Informational
Type: analytics_bioc
MITRE: Forced Authentication (T1187)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

A suspicious NTLM authentication attempt was made by a machine account.

## Goal

An attacker aims to exploit authentication protocols to steal credentials and enable lateral movement within the network.

## Response

Identify the source and target users and hosts involved in the NTLM authentication attempt. Monitor the users associated with the authentication for any further suspicious activities or unauthorized actions. Look for earlier connections to the source which may cause it to initiate the session. Investigate the root cause of the behavior and determine if it can be mitigated or blocked in the future.

## Variation 1: Rare and sensitive NTLM authentication with machine account

Name: Rare and sensitive NTLM authentication with machine account
Severity: Low
Description: A rare and sensitive NTLM authentication attempt was made by a machine account.
Response: Check for signs of data exfiltration from any internet-facing destination server. Identify the source and target users and hosts involved in the NTLM authentication attempt. Monitor the users associated with the authentication for any further suspicious activities or unauthorized actions. Look for earlier connections to the source which may cause it to initiate the session. Investigate the root cause of the behavior and determine if it can be mitigated or blocked in the future.
