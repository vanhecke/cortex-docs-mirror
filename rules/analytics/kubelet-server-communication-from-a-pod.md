# Kubelet server communication from a pod

ID: analytics/kubelet-server-communication-from-a-pod
Severity: Informational
Type: analytics_bioc
MITRE: Escape to Host (T1611), Container and Resource Discovery (T1613)
Tactics: Privilege Escalation (TA0004), Discovery (TA0007)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

The Kubelet server was accessed from within a pod, which may indicate an attempt to escape container boundaries or escalate privileges.

## Goal

Usage of the Kubelet server to attempt a container breakout or escalate privileges.

## Response

Examine the process on the pod to understand its purpose.

## Variation 1: Kubelet server communication from a pod by a first seen process

Name: Kubelet server communication from a pod by a first seen process
Severity: Low
