# Copy a process memory file

ID: analytics/copy-a-process-memory-file
Severity: High
Type: analytics_bioc
MITRE: OS Credential Dumping: Proc Filesystem (T1003.007)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Copy a process memory file using the dd utility.

## Goal

Read another process memory, mainly for credential access.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Copy a process memory file from a Kubernetes pod

Name: Copy a process memory file from a Kubernetes pod
