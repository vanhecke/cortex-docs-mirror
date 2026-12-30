# Possible brute force or configuration change attempt on cytool

ID: analytics/possible-brute-force-or-configuration-change-attempt-on-cytool
Severity: High
Type: analytics
MITRE: Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

An unusual amount of cytool commands were executed in a short period from a user who doesn't usually run these commands. This may indicate an attempt to guess the Administrator password.

## Goal

The attacker may disable the agent to perform malicious activities.

## Response

Verify which user ran these commands and if it is a legitimate behavior on this host.
