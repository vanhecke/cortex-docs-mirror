# Suspicious access to shadow file
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/suspicious-access-to-shadow-file

## Description

An unpopular process accessed the shadow file.

## Attacker's goals

Attackers may attempt to dump the contents of these sensitive files to perform offline password cracking.

## Investigative actions

Check the process for more suspicious activity. Check whether this was a legitimate action.

## Variations (fields that differ from the rule above)

### Suspicious access to shadow file in a Kubernetes Pod using a known text editor
Sev: Medium

**Description:**
An unpopular process accessed the shadow file in a Kubernetes Pod.

### Suspicious access to shadow file using a known text editor
Sev: Medium

### Suspicious access to shadow file in a Kubernetes Pod
Sev: Low

### Suspicious access to shadow file
Sev: Low
