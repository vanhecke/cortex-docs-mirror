# Possible brute force or configuration change attempt on cytool
Sev: High
Tactic: Credential Access (TA0006)
Tech: Brute Force: Password Guessing (T1110.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-brute-force-or-configuration-change-attempt-on-cytool

## Description

An unusual amount of cytool commands were executed in a short period from a user who doesn't usually run these commands. This may indicate an attempt to guess the Administrator password.

## Attacker's goals

The attacker may disable the agent to perform malicious activities.

## Investigative actions

Verify which user ran these commands and if it is a legitimate behavior on this host.
