# Execution of command from within a Kubernetes pod using kubelet credentials
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Access Token Manipulation (T1134)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/execution-of-command-from-within-a-kubernetes-pod-using-kubelet-credentials

## Description

A command was executed from within a Kubernetes pod using Kubelet credentials. This activity allows an attacker to impersonate the node and perform privileged operations against the cluster API.

## Attacker's goals

Usage of the Kubernetes API server to perform operations inside the cluster.

## Investigative actions

Check if there is an active attack against the Kubernetes cluster.

## Variations (fields that differ from the rule above)

### Unusual execution of command from within a Kubernetes pod using kubelet credentials
Sev: Medium
