# Suspicious process executed with a high integrity level
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism (T1548)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/suspicious-process-executed-with-a-high-integrity-level

## Description

A suspicious process was spawned with a High or System integrity level, which is higher than its parent process. This may indicate malicious privilege escalation.

## Attacker's goals

An attacker may attempt to gain higher privileges.

## Investigative actions

Check whether the command line executed is benign or normal for the host and/or user performing it. Investigate the endpoint to determine if it's a legitimate process that is supposed to run with privileges.

## Variations (fields that differ from the rule above)

### Suspicious process executed with a high integrity level
Sev: Low
