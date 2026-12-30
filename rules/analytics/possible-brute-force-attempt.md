# Possible Brute-Force attempt

ID: analytics/possible-brute-force-attempt
Severity: Informational
Type: analytics
MITRE: Brute Force (T1110), Remote Services (T1021)
Tactics: Credential Access (TA0006), Lateral Movement (TA0008)
Data sources: XDR Agent
Modules: Identity Analytics

A user account attempted to authenticate to a target an excessive number of times in a short period. This may indicate a brute-force attack.

## Goal

The attacker attempts to gain access to the accounts.

## Response

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.

## Variation 1: Possible Brute-Force attempt on a Honey User Account

Name: Possible Brute-Force attempt on a Honey User Account
Severity: Medium

## Variation 2: Possible Brute-Force attempt with a successful login and suspicious characteristics

Name: Possible Brute-Force attempt with a successful login and suspicious characteristics
Severity: Low
