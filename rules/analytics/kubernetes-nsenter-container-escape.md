# Kubernetes nsenter container escape
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Escape to Host (T1611)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/kubernetes-nsenter-container-escape

## Description

The nsenter command was used to execute a process in the context of the initialization process.

## Attacker's goals

Attackers may break out of a container to run commands on the host.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Kubernetes nsenter container escape from a new Pod
Sev: Medium

### Kubernetes nsenter container escape from a Pod
Sev: Low
