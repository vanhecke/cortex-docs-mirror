# Harvesting multiple Kubernetes pod tokens from within a Kubernetes pod
Sev: Medium
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552); Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics
ActP: 14 Days
TestP: 15 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/harvesting-multiple-kubernetes-pod-tokens-from-within-a-kubernetes-pod

## Description

A process within a Kubernetes pod accessed the service account tokens of multiple other pods by traversing the host filesystem.

## Attacker's goals

Harvest service account tokens from other pods to impersonate their identities and perform lateral movement or privilege escalation within the Kubernetes cluster.

## Investigative actions

Verify if the pod has a legitimate reason for a hostPath mount. Check if the harvested tokens were used to access the Kubernetes API server. Investigate which operations were performed with the stolen credentials. Look for additional suspicious activities from the same pod.

## Variations (fields that differ from the rule above)

### Harvesting multiple Kubernetes pod tokens from within a Kubernetes pod via an interactive shell
Sev: High
