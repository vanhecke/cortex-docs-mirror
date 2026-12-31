# Kubernetes Privileged Pod Creation
Sev: Informational
Tactic: Privilege Escalation (TA0004); Execution (TA0002)
Tech: Escape to Host (T1611); Deploy Container (T1610)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-privileged-pod-creation

## Description

An identity created a Kubernetes pod with a privileged container. This may indicate an adversary attempting to access that host's filesystem or gain root access to the host.

## Attacker's goals

Gain access to the host's filesystem. Gain root access to the host.

## Investigative actions

Check the identity's role designation in the organization. Inspect for any additional suspicious activities inside the Kubernetes Pod.

## Variations (fields that differ from the rule above)

### Kubernetes Privileged Pod Creation for the first time in the cluster
Sev: Low

### Kubernetes Privileged Pod Creation for the first time in the namespace
Sev: Low

### Kubernetes Privileged Pod Creation for the first time by the identity
Sev: Low
