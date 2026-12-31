# Suspicious process execution in a privileged container
Sev: Informational
Tactic: Execution (TA0002); Privilege Escalation (TA0004)
Tech: Container Administration Command (T1609); Escape to Host (T1611)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-process-execution-in-a-privileged-container

## Description

A process was executed in a privileged Kubernetes Pod for the first time in the past 30 days.

## Attacker's goals

Perform lateral movement to new hosts to expand the foothold within a network and gain higher privileges.

## Investigative actions

Investigate the processes being spawned on the host for malicious activities. Correlate the command run from the host and understand which software initiated it.

## Variations (fields that differ from the rule above)

### Suspicious process execution in a new privileged container
