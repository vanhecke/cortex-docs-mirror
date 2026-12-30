# Remote code execution into Kubernetes Pod

ID: analytics/remote-code-execution-into-kubernetes-pod
Severity: Informational
Type: analytics_bioc
MITRE: Container Administration Command (T1609)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

A container administration service was used to execute commands within a Kubernetes Pod.

## Goal

Attackers may use the container administration commands to execute commands within a Kubernetes Pod.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Remote code execution into Kubernetes Pod from another Pod for the first time

Name: Remote code execution into Kubernetes Pod from another Pod for the first time
Severity: Medium

## Variation 2: Remote code execution into Kubernetes Pod from another Pod

Name: Remote code execution into Kubernetes Pod from another Pod
Severity: Low
