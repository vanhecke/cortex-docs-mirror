# NTLM Brute Force
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force (T1110)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ntlm-brute-force

## Description

A user account attempted to authenticate to a target using NTLM an excessive number of times in a short period. This may indicate an NTLM brute force attack.

## Attacker's goals

The attacker attempts to gain access to the accounts.

## Investigative actions

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.

## Variations (fields that differ from the rule above)

### NTLM brute force on a sensitive user
Sev: Medium

**Description:**
A user account attempted to authenticate to a target using NTLM an excessive number of times in a short period on a sensitive account. This may indicate an NTLM brute force attack.

### High-frequency NTLM brute force attempts detected
Sev: Low

**Description:**
A user account attempted to authenticate to a target using NTLM an excessive number of times and with high frequency. This may indicate an NTLM brute force attack.
