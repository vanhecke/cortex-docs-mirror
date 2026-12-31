# Kubernetes version disclosure
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Container and Resource Discovery (T1613)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/kubernetes-version-disclosure

## Description

The Kubernetes API server was inquired about the Kubernetes version by a process from within a pod.

## Attacker's goals

Usage of the Kubernetes API server to disclose information about the Kubernetes environment.

## Investigative actions

Check if there is an active attack against the Kubernetes cluster.
