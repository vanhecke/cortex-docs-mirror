# Kubernetes pod creation with host network

ID: analytics/kubernetes-pod-creation-with-host-network
Severity: Informational
Type: analytics_bioc
MITRE: Escape to Host (T1611), Deploy Container (T1610)
Tactics: Privilege Escalation (TA0004), Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An identity created a Kubernetes pod attached to the host network. This may indicate an adversary attempting to access services bound to localhost, sniff traffic on any interface on the host, and potentially bypass the network policy.

## Goal

Access services bound to localhost. Sniff traffic on any interface on the host. Bypass network policy.

## Response

Check the identity's role designation in the organization. Inspect for any unusual access to localhost services. Inspect for any network sniffing tool being used inside the Kubernetes Pod.

## Variation 1: Kubernetes pod creation with host network for the first time in the cluster

Name: Kubernetes pod creation with host network for the first time in the cluster
Severity: Low

## Variation 2: Kubernetes pod creation with host network for the first time in the namespace

Name: Kubernetes pod creation with host network for the first time in the namespace
Severity: Low

## Variation 3: Kubernetes pod creation with host network for the first time by the identity

Name: Kubernetes pod creation with host network for the first time by the identity
Severity: Low
