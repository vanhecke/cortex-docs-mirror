# Kubernetes pod creation with host network
Sev: Informational
Tactic: Privilege Escalation (TA0004); Execution (TA0002)
Tech: Escape to Host (T1611); Deploy Container (T1610)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-pod-creation-with-host-network

## Description

An identity created a Kubernetes pod attached to the host network. This may indicate an adversary attempting to access services bound to localhost, sniff traffic on any interface on the host, and potentially bypass the network policy.

## Attacker's goals

Access services bound to localhost. Sniff traffic on any interface on the host. Bypass network policy.

## Investigative actions

Check the identity's role designation in the organization. Inspect for any unusual access to localhost services. Inspect for any network sniffing tool being used inside the Kubernetes Pod.

## Variations (fields that differ from the rule above)

### Kubernetes pod creation with host network for the first time in the cluster
Sev: Low

### Kubernetes pod creation with host network for the first time in the namespace
Sev: Low

### Kubernetes pod creation with host network for the first time by the identity
Sev: Low
