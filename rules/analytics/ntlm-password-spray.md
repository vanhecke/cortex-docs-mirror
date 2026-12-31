# NTLM Password Spray
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Spraying (T1110.003)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ntlm-password-spray

## Description

A single host tried to perform an unusual amount of login attempts using NTLM in a short period of time. This may be indicative of a NTLM password spray attack.

## Attacker's goals

The attacker may attempt to guess user credential by password spray attack over multiple machines.

## Investigative actions

Verify any successful authentication made by one of the user accounts referenced by the alert, as these may indicate the attacker managed to guess the credentials.

## Variations (fields that differ from the rule above)

### NTLM password spray on a sensitive entity
Sev: Low

**Description:**
A single host tried to perform an unusual amount of login attempts using NTLM in a short period of time on a sensitive entity. This may be indicative of a NTLM password spray attack.
