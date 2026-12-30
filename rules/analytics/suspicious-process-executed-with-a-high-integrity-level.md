# Suspicious process executed with a high integrity level

ID: analytics/suspicious-process-executed-with-a-high-integrity-level
Severity: Informational
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism (T1548)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent

A suspicious process was spawned with a High or System integrity level, which is higher than its parent process. This may indicate malicious privilege escalation.

## Goal

An attacker may attempt to gain higher privileges.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if it's a legitimate process that is supposed to run with privileges.

## Variation 1: Suspicious process executed with a high integrity level

Severity: Low
