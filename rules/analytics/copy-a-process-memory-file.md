# Copy a process memory file
Sev: High
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping: Proc Filesystem (T1003.007)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/copy-a-process-memory-file

## Description

Copy a process memory file using the dd utility.

## Attacker's goals

Read another process memory, mainly for credential access.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### Copy a process memory file from a Kubernetes pod
