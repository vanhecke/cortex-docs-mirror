# Kubernetes Pod Created With Sensitive Volume

ID: analytics/kubernetes-pod-created-with-sensitive-volume
Severity: Informational
Type: analytics_bioc
MITRE: Escape to Host (T1611), Deploy Container (T1610)
Tactics: Privilege Escalation (TA0004), Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An identity created a Kubernetes Pod with a sensitive volume, allowing the Pod to have read or write permissions on the host's filesystem This could suggest an effort by an adversary to access sensitive files on the host and employ techniques for escalating privileges.

## Goal

Gain access to the host's filesystem. Gain root access to the host.

## Response

Check the identity's role designation in the organization. Inspect for any additional suspicious activities inside the Kubernetes Pod.

## Variation 1: Kubernetes Pod Created With Sensitive Volume for the first time in the cluster

Name: Kubernetes Pod Created With Sensitive Volume for the first time in the cluster
Severity: Low

## Variation 2: Kubernetes Pod Created With Sensitive Volume for the first time in the namespace

Name: Kubernetes Pod Created With Sensitive Volume for the first time in the namespace
Severity: Low

## Variation 3: Kubernetes Pod Created With Sensitive Volume for the first time by the identity

Name: Kubernetes Pod Created With Sensitive Volume for the first time by the identity
Severity: Low
