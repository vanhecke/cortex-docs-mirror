# Suspicious process execution in a privileged container

ID: analytics/suspicious-process-execution-in-a-privileged-container
Severity: Informational
Type: analytics_bioc
MITRE: Container Administration Command (T1609), Escape to Host (T1611)
Tactics: Execution (TA0002), Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

A process was executed in a privileged Kubernetes Pod for the first time in the past 30 days.

## Goal

Perform lateral movement to new hosts to expand the foothold within a network and gain higher privileges.

## Response

Investigate the processes being spawned on the host for malicious activities. Correlate the command run from the host and understand which software initiated it.

## Variation 1: Suspicious process execution in a new privileged container

Name: Suspicious process execution in a new privileged container
