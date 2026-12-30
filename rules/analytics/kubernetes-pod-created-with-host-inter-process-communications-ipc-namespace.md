# Kubernetes Pod Created with host Inter Process Communications (IPC) namespace

ID: analytics/kubernetes-pod-created-with-host-inter-process-communications-ipc-namespace
Severity: Informational
Type: analytics_bioc
MITRE: Escape to Host (T1611), Deploy Container (T1610)
Tactics: Privilege Escalation (TA0004), Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An identity created a Kubernetes pod with the host Inter Process Communications (IPC) namespace. This may indicate an adversary attempting to access data used by other pods that use the host's IPC namespace.

## Goal

Access data used by other pods that use the host's IPC namespace.

## Response

Check the identity's role designation in the organization. Inspect for any files in the /dev/shm shared memory location. Inspect for any IPC facilities being used with /usr/bin/ipcs.

## Variation 1: Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time in the cluster

Name: Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time in the cluster
Severity: Low

## Variation 2: Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time in the namespace

Name: Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time in the namespace
Severity: Low

## Variation 3: Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time by the identity

Name: Kubernetes Pod Created with host Inter Process Communications (IPC) namespace for the first time by the identity
Severity: Low
