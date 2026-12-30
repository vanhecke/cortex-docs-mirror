# Unusual compressed file password protection

ID: analytics/unusual-compressed-file-password-protection
Severity: Low
Type: analytics_bioc
MITRE: Archive Collected Data: Archive via Utility (T1560.001)
Tactics: Collection (TA0009)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

An adversary might compress sensitive files with password protection to bypass security mitigations when attempting to exfiltrate them.

## Goal

Exfiltrate or hide sensitive data.

## Response

Check if the action was done using an automation service. Check if there are any other suspicious activities originated from the same machine/executing user.

## Variation 1: Unusual compressed file password protection in a Kubernetes pod

Name: Unusual compressed file password protection in a Kubernetes pod
