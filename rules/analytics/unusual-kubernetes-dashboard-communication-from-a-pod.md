# Unusual Kubernetes dashboard communication from a pod
Sev: Low
Tactic: Discovery (TA0007)
Tech: Container and Resource Discovery (T1613)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-kubernetes-dashboard-communication-from-a-pod

## Description

The Kubernetes dashboard was accessed by an unusual pod within the environment.

## Attacker's goals

Usage of the Kubernetes dashboard to perform operations inside the cluster.

## Investigative actions

Check if there is an active attack against the Kubernetes cluster.

## Variations (fields that differ from the rule above)

### Unusual Kubernetes dashboard communication from a new pod
Sev: Informational
