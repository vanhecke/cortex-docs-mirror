# Kubernetes nsenter container escape

ID: analytics/kubernetes-nsenter-container-escape
Severity: Informational
Type: analytics_bioc
MITRE: Escape to Host (T1611)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

The nsenter command was used to execute a process in the context of the initialization process.

## Goal

Attackers may break out of a container to run commands on the host.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Kubernetes nsenter container escape from a new Pod

Name: Kubernetes nsenter container escape from a new Pod
Severity: Medium

## Variation 2: Kubernetes nsenter container escape from a Pod

Name: Kubernetes nsenter container escape from a Pod
Severity: Low
