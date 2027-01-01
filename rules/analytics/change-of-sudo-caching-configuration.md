# Change of sudo caching configuration
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism: Sudo and Sudo Caching (T1548.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/change-of-sudo-caching-configuration

## Description

Change of sudo caching configuration may have been intended to enable privilege escalation.

## Attacker's goals

Attackers may use the sudoers file to elevate privileges.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### Change of sudo caching configuration in a Kubernetes pod
