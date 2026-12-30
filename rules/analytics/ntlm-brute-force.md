# NTLM Brute Force

ID: analytics/ntlm-brute-force
Severity: Informational
Type: analytics
MITRE: Brute Force (T1110)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Modules: Identity Analytics

A user account attempted to authenticate to a target using NTLM an excessive number of times in a short period. This may indicate an NTLM brute force attack.

## Goal

The attacker attempts to gain access to the accounts.

## Response

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.

## Variation 1: NTLM brute force on a sensitive user

Name: NTLM brute force on a sensitive user
Severity: Medium
Description: A user account attempted to authenticate to a target using NTLM an excessive number of times in a short period on a sensitive account. This may indicate an NTLM brute force attack.

## Variation 2: High-frequency NTLM brute force attempts detected

Name: High-frequency NTLM brute force attempts detected
Severity: Low
Description: A user account attempted to authenticate to a target using NTLM an excessive number of times and with high frequency. This may indicate an NTLM brute force attack.
