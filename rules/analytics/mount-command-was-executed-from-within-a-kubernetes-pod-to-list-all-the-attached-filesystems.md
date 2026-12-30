# Mount command was executed from within a Kubernetes pod to list all the attached filesystems

ID: analytics/mount-command-was-executed-from-within-a-kubernetes-pod-to-list-all-the-attached-filesystems
Severity: Low
Type: analytics_bioc
MITRE: Escape to Host (T1611)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Kubernetes - AGENT

The mount command was executed inside a Kubernetes pod to list all the attached filesystems, which may serve as a precursor to container escape and host filesystem access.

## Goal

Access to the host filesystem.

## Response

Look for additional suspicious activities. Verify if there was an attempt to access the host system.

## Variation 1: Unusual mount command was executed from within a Kubernetes pod to list all the attached filesystems

Name: Unusual mount command was executed from within a Kubernetes pod to list all the attached filesystems
Severity: Medium
