# Suspicious Kubernetes pod token access
Sev: Medium
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-kubernetes-pod-token-access

## Description

A Kubernetes pod has accessed the access token of another pod. This could indicate potential unauthorized access or a security breach within the cluster.

## Attacker's goals

Gain access to the Kubernetes environment.

## Investigative actions

Look for additional suspicious activities. Verify if the exposed credentials were used to access the API server. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variations (fields that differ from the rule above)

### Suspicious Kubernetes pod token access via remote access
Sev: High

### Suspicious Kubernetes pod token access by an unusual pod
Sev: High

### Suspicious Kubernetes pod token access by an unusual process
