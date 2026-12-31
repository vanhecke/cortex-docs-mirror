# Unprivileged process opened a registry hive
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unprivileged-process-opened-a-registry-hive

## Description

An unprivileged process opened a registry hive directly.

## Attacker's goals

An attacker may attempt to gain higher privileges.

## Investigative actions

Check whether the command line executed is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if it's a legitimate process that is supposed to run with privileges.
