# Mount command was executed from within a Kubernetes pod to list all the attached filesystems
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Escape to Host (T1611)
ReqData: XDR Agent
Tags: Kubernetes - AGENT
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/mount-command-was-executed-from-within-a-kubernetes-pod-to-list-all-the-attached-filesystems

## Description

The mount command was executed inside a Kubernetes pod to list all the attached filesystems, which may serve as a precursor to container escape and host filesystem access.

## Attacker's goals

Access to the host filesystem.

## Investigative actions

Look for additional suspicious activities. Verify if there was an attempt to access the host system.

## Variations (fields that differ from the rule above)

### Unusual mount command was executed from within a Kubernetes pod to list all the attached filesystems
Sev: Medium
