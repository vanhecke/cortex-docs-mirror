# Kubernetes environment enumeration activity

ID: analytics/kubernetes-environment-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Container and Resource Discovery (T1613)
Tactics: Discovery (TA0007)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

Multiple resources within a Kubernetes cluster were enumerated. This may indicate an adversary attempting to map the Kubernetes environment and discover resources that may assist to perform additional attacks within the environment.

## Goal

Map the Kubernetes cluster environment and detect potential resources to abuse.

## Response

Identify which Kubernetes resources were discovered. Investigate whether affected resources were used to extract sensitive information.

## Variation 1: Kubernetes environment enumeration activity from a pod

Name: Kubernetes environment enumeration activity from a pod
Severity: Medium

## Variation 2: Suspicious Kubernetes environment enumeration activity

Name: Suspicious Kubernetes environment enumeration activity
Severity: Low
