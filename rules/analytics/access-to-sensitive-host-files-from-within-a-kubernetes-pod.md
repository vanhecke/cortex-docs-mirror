# Access to sensitive host files from within a Kubernetes pod

ID: analytics/access-to-sensitive-host-files-from-within-a-kubernetes-pod
Severity: Low
Type: analytics_bioc
MITRE: Escape to Host (T1611)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics

A process accessed sensitive host files inside a Kubernetes pod, indicating a potential container escape or privilege escalation attempt.

## Goal

Access to the host filesystem.

## Response

Look for additional suspicious activities. Verify if the exposed files were used for malicious activity. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variation 1: Access to sensitive host files from within a Kubernetes pod via an interactive shell

Name: Access to sensitive host files from within a Kubernetes pod via an interactive shell

## Variation 2: Unusual access to sensitive host files from within a Kubernetes pod

Name: Unusual access to sensitive host files from within a Kubernetes pod
