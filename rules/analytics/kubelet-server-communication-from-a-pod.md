# Kubelet server communication from a pod
Sev: Informational
Tactic: Privilege Escalation (TA0004); Discovery (TA0007)
Tech: Escape to Host (T1611); Container and Resource Discovery (T1613)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/kubelet-server-communication-from-a-pod

## Description

The Kubelet server was accessed from within a pod, which may indicate an attempt to escape container boundaries or escalate privileges.

## Attacker's goals

Usage of the Kubelet server to attempt a container breakout or escalate privileges.

## Investigative actions

Examine the process on the pod to understand its purpose.

## Variations (fields that differ from the rule above)

### Kubelet server communication from a pod by a first seen process
Sev: Low
