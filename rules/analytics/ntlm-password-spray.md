# NTLM Password Spray

ID: analytics/ntlm-password-spray
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Spraying (T1110.003)
Tactics: Credential Access (TA0006)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent
Modules: Identity Analytics

A single host tried to perform an unusual amount of login attempts using NTLM in a short period of time. This may be indicative of a NTLM password spray attack.

## Goal

The attacker may attempt to guess user credential by password spray attack over multiple machines.

## Response

Verify any successful authentication made by one of the user accounts referenced by the alert, as these may indicate the attacker managed to guess the credentials.

## Variation 1: NTLM password spray on a sensitive entity

Name: NTLM password spray on a sensitive entity
Severity: Low
Description: A single host tried to perform an unusual amount of login attempts using NTLM in a short period of time on a sensitive entity. This may be indicative of a NTLM password spray attack.
