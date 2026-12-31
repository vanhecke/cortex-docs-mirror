# Write access to sensitive host files from within a Kubernetes pod
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Escape to Host (T1611)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Sensitive File Access Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/write-access-to-sensitive-host-files-from-within-a-kubernetes-pod

## Description

A process wrote to sensitive host files from within a Kubernetes pod, indicating a potential container escape or host compromise attempt.

## Attacker's goals

Modify sensitive host files for persistence, privilege escalation, or container escape.

## Investigative actions

Look for additional suspicious activities from the same pod. Verify if the written files were modified maliciously (e.g., backdoor accounts in /etc/shadow). Investigate the bind mount configuration that allowed host filesystem write access. Check if the container has elevated privileges or capabilities.

## Variations (fields that differ from the rule above)

### Write access to sensitive host files from within a Kubernetes pod via an interactive shell
Sev: High

### Write access to sensitive host files from within a Kubernetes pod in a privileged or scanning context
Sev: Medium

### Unusual write access to sensitive host files from within a Kubernetes pod
Sev: Medium
