# Kubernetes Pod created with host process ID (PID) namespace

ID: analytics/kubernetes-pod-created-with-host-process-id-pid-namespace
Severity: Informational
Type: analytics_bioc
MITRE: Escape to Host (T1611), Deploy Container (T1610)
Tactics: Privilege Escalation (TA0004), Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An identity created a Kubernetes pod with the host process ID (PID) namespace. This may indicate an adversary attempting to access processes running on the host, which could allow escalating privileges to root.

## Goal

View processes on the host. View the environment variables for each pod on the host. View the file descriptors for each pod on the host. Kill processes on the node.

## Response

Check the identity's role designation in the organization. Inspect for any additional suspicious activities inside the Kubernetes Pod.

## Variation 1: Kubernetes Pod created with host process ID (PID) namespace for the first time in the cluster

Name: Kubernetes Pod created with host process ID (PID) namespace for the first time in the cluster
Severity: Low

## Variation 2: Kubernetes Pod created with host process ID (PID) namespace for the first time in the namespace

Name: Kubernetes Pod created with host process ID (PID) namespace for the first time in the namespace
Severity: Low

## Variation 3: Kubernetes Pod created with host process ID (PID) namespace for the first time by the identity

Name: Kubernetes Pod created with host process ID (PID) namespace for the first time by the identity
Severity: Low
