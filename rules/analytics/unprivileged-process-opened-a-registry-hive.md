# Unprivileged process opened a registry hive

ID: analytics/unprivileged-process-opened-a-registry-hive
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

An unprivileged process opened a registry hive directly.

## Goal

An attacker may attempt to gain higher privileges.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if it's a legitimate process that is supposed to run with privileges.
