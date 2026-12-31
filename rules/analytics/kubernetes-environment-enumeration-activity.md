# Kubernetes environment enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Container and Resource Discovery (T1613)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-environment-enumeration-activity

## Description

Multiple resources within a Kubernetes cluster were enumerated. This may indicate an adversary attempting to map the Kubernetes environment and discover resources that may assist to perform additional attacks within the environment.

## Attacker's goals

Map the Kubernetes cluster environment and detect potential resources to abuse.

## Investigative actions

Identify which Kubernetes resources were discovered. Investigate whether affected resources were used to extract sensitive information.

## Variations (fields that differ from the rule above)

### Kubernetes environment enumeration activity from a pod
Sev: Medium

### Suspicious Kubernetes environment enumeration activity
Sev: Low
