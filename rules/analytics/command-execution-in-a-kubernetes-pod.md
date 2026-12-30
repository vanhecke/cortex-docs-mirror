# Command execution in a Kubernetes pod

ID: analytics/command-execution-in-a-kubernetes-pod
Severity: Informational
Type: analytics_bioc
MITRE: Container Administration Command (T1609)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

Container administration commands were executed within a Kubernetes pod.

## Goal

Attackers may use the container administration commands to execute commands within a Kubernetes Pod.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Command execution in a Kubernetes pod for the first time

Name: Command execution in a Kubernetes pod for the first time
Severity: Low

## Variation 2: Command execution in a Kubernetes pod in the kube-system namespace

Name: Command execution in a Kubernetes pod in the kube-system namespace
