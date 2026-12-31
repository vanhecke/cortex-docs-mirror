# NTLM Brute Force on an Administrator Account
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Brute Force (T1110)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ntlm-brute-force-on-an-administrator-account

## Description

An administrator account attempted to authenticate using NTLM to a target an excessive number of times in a short period. This may indicate an NTLM brute-force attack.

## Attacker's goals

The attacker attempts to gain access to the administrator accounts.

## Investigative actions

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.
