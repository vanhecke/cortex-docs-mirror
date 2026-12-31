# Command execution in a Kubernetes pod
Sev: Informational
Tactic: Execution (TA0002)
Tech: Container Administration Command (T1609)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/command-execution-in-a-kubernetes-pod

## Description

Container administration commands were executed within a Kubernetes pod.

## Attacker's goals

Attackers may use the container administration commands to execute commands within a Kubernetes Pod.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Command execution in a Kubernetes pod for the first time
Sev: Low

### Command execution in a Kubernetes pod in the kube-system namespace
