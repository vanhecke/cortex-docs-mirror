# Possible Brute-Force attempt
Sev: Informational
Tactic: Credential Access (TA0006); Lateral Movement (TA0008)
Tech: Brute Force (T1110); Remote Services (T1021)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 15 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-brute-force-attempt

## Description

A user account attempted to authenticate to a target an excessive number of times in a short period. This may indicate a brute-force attack.

## Attacker's goals

The attacker attempts to gain access to the accounts.

## Investigative actions

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.

## Variations (fields that differ from the rule above)

### Possible Brute-Force attempt on a Honey User Account
Sev: Medium

### Possible Brute-Force attempt with a successful login and suspicious characteristics
Sev: Low
