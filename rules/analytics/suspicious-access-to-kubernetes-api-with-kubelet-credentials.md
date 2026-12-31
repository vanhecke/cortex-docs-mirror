# Suspicious access to Kubernetes API with kubelet credentials
Sev: Low
Tactic: Exfiltration (TA0010); Collection (TA0009)
Tech: Data from Cloud Storage (T1530); Automated Exfiltration (T1020)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-access-to-kubernetes-api-with-kubelet-credentials

## Description

A combination of signals has been detected indicating that kubelet credentials were used inside a pod to access the Kubernetes API. This activity suggests an attempt to escalate privileges or move laterally within the cluster.

## Attacker's goals

Usage of the Kubernetes API server to perform operations inside the cluster.

## Investigative actions

Check if there is an active attack against the Kubernetes cluster.

## Variations (fields that differ from the rule above)

### Suspicious access to Kubernetes API with kubelet credentials from unusual pod
Sev: Medium
