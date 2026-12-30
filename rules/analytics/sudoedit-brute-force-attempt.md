# Sudoedit Brute force attempt

ID: analytics/sudoedit-brute-force-attempt
Severity: Medium
Type: analytics
MITRE: Exploitation for Privilege Escalation (T1068)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent

An unusual amount of sudoedit commands executed in a short period of time. This may indicate an attempt to exploit CVE-2021-3156.

## Goal

The attacker may gain higher privileges via exploitation of sudoedit.

## Response

Verify that the current version of sudo in not vulnerable to CVE-2021-3156.
