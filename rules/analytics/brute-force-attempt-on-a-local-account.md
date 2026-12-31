# Brute-force attempt on a local account
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force (T1110)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 15 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/brute-force-attempt-on-a-local-account

## Description

A local user account failed to log in multiple times in a short time period. This may indicate a brute-force attack.

## Attacker's goals

The attacker attempts to gain access to the account.

## Investigative actions

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.

## Variations (fields that differ from the rule above)

### Brute force on a local account
Sev: Low
