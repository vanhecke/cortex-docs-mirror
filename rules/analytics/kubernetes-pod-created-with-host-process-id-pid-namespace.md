# Kubernetes Pod created with host process ID (PID) namespace
Sev: Informational
Tactic: Privilege Escalation (TA0004); Execution (TA0002)
Tech: Escape to Host (T1611); Deploy Container (T1610)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-pod-created-with-host-process-id-pid-namespace

## Description

An identity created a Kubernetes pod with the host process ID (PID) namespace. This may indicate an adversary attempting to access processes running on the host, which could allow escalating privileges to root.

## Attacker's goals

View processes on the host. View the environment variables for each pod on the host. View the file descriptors for each pod on the host. Kill processes on the node.

## Investigative actions

Check the identity's role designation in the organization. Inspect for any additional suspicious activities inside the Kubernetes Pod.

## Variations (fields that differ from the rule above)

### Kubernetes Pod created with host process ID (PID) namespace for the first time in the cluster
Sev: Low

### Kubernetes Pod created with host process ID (PID) namespace for the first time in the namespace
Sev: Low

### Kubernetes Pod created with host process ID (PID) namespace for the first time by the identity
Sev: Low
