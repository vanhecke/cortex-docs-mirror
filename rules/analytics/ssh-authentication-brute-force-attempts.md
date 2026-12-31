# SSH authentication brute force attempts
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force (T1110)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: 15 Minutes
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/ssh-authentication-brute-force-attempts

## Description

A user attempted to authenticate via SSH an excessive number of times in a short period. This may indicate a brute force attack.

## Attacker's goals

Attackers attempt to log in to a remote host.

## Investigative actions

Verify any successful authentication by the user account referenced by the alert, as these can indicate the attacker managed to guess the credentials.

## Variations (fields that differ from the rule above)

### Successful SSH Brute Force
Sev: Low

**Description:**
A user successfully authenticated via SSH after an excessive number of failures in a short period.

### Possible SSH Brute Force
Sev: Low
