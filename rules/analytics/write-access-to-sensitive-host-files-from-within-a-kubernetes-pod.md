# Write access to sensitive host files from within a Kubernetes pod

ID: analytics/write-access-to-sensitive-host-files-from-within-a-kubernetes-pod
Severity: Low
Type: analytics_bioc
MITRE: Escape to Host (T1611)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Kubernetes Sensitive File Access Analytics

A process wrote to sensitive host files from within a Kubernetes pod, indicating a potential container escape or host compromise attempt.

## Goal

Modify sensitive host files for persistence, privilege escalation, or container escape.

## Response

Look for additional suspicious activities from the same pod. Verify if the written files were modified maliciously (e.g., backdoor accounts in /etc/shadow). Investigate the bind mount configuration that allowed host filesystem write access. Check if the container has elevated privileges or capabilities.

## Variation 1: Write access to sensitive host files from within a Kubernetes pod via an interactive shell

Name: Write access to sensitive host files from within a Kubernetes pod via an interactive shell
Severity: High

## Variation 2: Write access to sensitive host files from within a Kubernetes pod in a privileged or scanning context

Name: Write access to sensitive host files from within a Kubernetes pod in a privileged or scanning context
Severity: Medium

## Variation 3: Unusual write access to sensitive host files from within a Kubernetes pod

Name: Unusual write access to sensitive host files from within a Kubernetes pod
Severity: Medium
