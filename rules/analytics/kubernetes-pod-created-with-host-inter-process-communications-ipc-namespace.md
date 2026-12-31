# Kubernetes Pod Created with host Inter Process Communications (IPC) namespace
Sev: Informational
Tactic: Privilege Escalation (TA0004); Execution (TA0002)
Tech: Escape to Host (T1611); Deploy Container (T1610)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-pod-created-with-host-inter-process-communications-ipc-namespace

## Description

An identity created a Kubernetes pod with the host Inter Process Communications (IPC) namespace. This may indicate an adversary attempting to access data used by other pods that use the host's IPC namespace.

## Attacker's goals

Access data used by other pods that use the host's IPC namespace.

## Investigative actions

Check the identity's role designation in the organization. Inspect for any files in the /dev/shm shared memory location. Inspect for any IPC facilities being used with /usr/bin/ipcs.

## Variations (fields that differ from the rule above)

### Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time in the cluster
Sev: Low

### Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time in the namespace
Sev: Low

### Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time by the identity
Sev: Low
