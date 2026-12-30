# Kubernetes Privileged Pod Creation

ID: analytics/kubernetes-privileged-pod-creation
Severity: Informational
Type: analytics_bioc
MITRE: Escape to Host (T1611), Deploy Container (T1610)
Tactics: Privilege Escalation (TA0004), Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An identity created a Kubernetes pod with a privileged container. This may indicate an adversary attempting to access that host's filesystem or gain root access to the host.

## Goal

Gain access to the host's filesystem. Gain root access to the host.

## Response

Check the identity's role designation in the organization. Inspect for any additional suspicious activities inside the Kubernetes Pod.

## Variation 1: Kubernetes Privileged Pod Creation for the first time in the cluster

Name: Kubernetes Privileged Pod Creation for the first time in the cluster
Severity: Low

## Variation 2: Kubernetes Privileged Pod Creation for the first time in the namespace

Name: Kubernetes Privileged Pod Creation for the first time in the namespace
Severity: Low

## Variation 3: Kubernetes Privileged Pod Creation for the first time by the identity

Name: Kubernetes Privileged Pod Creation for the first time by the identity
Severity: Low
