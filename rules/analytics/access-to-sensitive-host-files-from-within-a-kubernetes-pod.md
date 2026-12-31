# Access to sensitive host files from within a Kubernetes pod
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Escape to Host (T1611)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics, Kubernetes Sensitive File Access Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/access-to-sensitive-host-files-from-within-a-kubernetes-pod

## Description

A process accessed sensitive host files inside a Kubernetes pod, indicating a potential container escape or privilege escalation attempt.

## Attacker's goals

Access to the host filesystem.

## Investigative actions

Look for additional suspicious activities. Verify if the exposed files were used for malicious activity. Investigate which operations were used against the Kubernetes cluster with the exposed credentials.

## Variations (fields that differ from the rule above)

### Access to sensitive host files from within a Kubernetes pod via an interactive shell

### Unusual access to sensitive host files from within a Kubernetes pod
