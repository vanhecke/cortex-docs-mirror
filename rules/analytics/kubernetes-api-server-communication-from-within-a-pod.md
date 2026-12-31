# Kubernetes API server communication from within a pod
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Container and Resource Discovery (T1613)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-api-server-communication-from-within-a-pod

## Description

The Kubernetes API server was accessed from within a pod.

## Attacker's goals

Usage of the Kubernetes API server to perform operations inside the cluster.

## Investigative actions

Check if there is an active attack against the Kubernetes cluster.

## Variations (fields that differ from the rule above)

### Unusual Kubernetes API server communication from within a pod performed by curl process
Sev: Medium

### Unusual Kubernetes API server communication from within a pod
Sev: Low
