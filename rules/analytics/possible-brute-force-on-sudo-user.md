# Possible brute force on sudo user
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Guessing (T1110.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-brute-force-on-sudo-user

## Description

A user executed an unusual amount of sudo commands in a short time period. This may indicate an attempt to guess the sudo password.

## Attacker's goals

The attacker may gain full privileges to the host.

## Investigative actions

Verify which user ran these commands and if it is a legitimate behavior on this host.

## Variations (fields that differ from the rule above)

### Possible brute force on sudo user
Sev: Low
