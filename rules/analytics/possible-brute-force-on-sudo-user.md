# Possible brute force on sudo user

ID: analytics/possible-brute-force-on-sudo-user
Severity: Informational
Type: analytics
MITRE: Brute Force: Password Guessing (T1110.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

A user executed an unusual amount of sudo commands in a short time period. This may indicate an attempt to guess the sudo password.

## Goal

The attacker may gain full privileges to the host.

## Response

Verify which user ran these commands and if it is a legitimate behavior on this host.

## Variation 1: Possible brute force on sudo user

Severity: Low
