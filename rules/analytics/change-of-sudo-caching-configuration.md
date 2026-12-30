# Change of sudo caching configuration

ID: analytics/change-of-sudo-caching-configuration
Severity: Low
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism: Sudo and Sudo Caching (T1548.003)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Containers

Change of sudo caching configuration may have been intended to enable privilege escalation.

## Goal

Attackers may use the sudoers file to elevate privileges.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Change of sudo caching configuration in a Kubernetes pod

Name: Change of sudo caching configuration in a Kubernetes pod
