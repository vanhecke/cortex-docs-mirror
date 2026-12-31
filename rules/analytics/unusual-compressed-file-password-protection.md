# Unusual compressed file password protection
Sev: Low
Tactic: Collection (TA0009)
Tech: Archive Collected Data: Archive via Utility (T1560.001)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-compressed-file-password-protection

## Description

An adversary might compress sensitive files with password protection to bypass security mitigations when attempting to exfiltrate them.

## Attacker's goals

Exfiltrate or hide sensitive data.

## Investigative actions

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.

## Variations (fields that differ from the rule above)

### Unusual compressed file password protection in a Kubernetes pod
