# Remote code execution into Kubernetes Pod
Sev: Informational
Tactic: Execution (TA0002)
Tech: Container Administration Command (T1609)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/remote-code-execution-into-kubernetes-pod

## Description

A container administration service was used to execute commands within a Kubernetes Pod.

## Attacker's goals

Attackers may use the container administration commands to execute commands within a Kubernetes Pod.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### Remote code execution into Kubernetes Pod from another Pod for the first time
Sev: Medium

### Remote code execution into Kubernetes Pod from another Pod
Sev: Low
