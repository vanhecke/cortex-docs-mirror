# NTLM Brute Force on a Service Account
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Brute Force (T1110)
ReqData: XDR Agent
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ntlm-brute-force-on-a-service-account

## Description

A service account attempted to authenticate to a target using NTLM an excessive number of times in a short period. This may indicate a NTLM brute-force attack.

## Attacker's goals

The attacker attempts to gain access to the service accounts.

## Investigative actions

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.
