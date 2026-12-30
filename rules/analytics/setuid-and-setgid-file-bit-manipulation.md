# Setuid and Setgid file bit manipulation

ID: analytics/setuid-and-setgid-file-bit-manipulation
Severity: Low
Type: analytics_bioc
MITRE: Abuse Elevation Control Mechanism: Setuid and Setgid (T1548.001)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

The setuid or setgid bits were set on a file.

## Goal

Attackers may try to run the executable application as a different user.

## Response

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variation 1: Setuid and Setgid file bit manipulation in a Kubernetes pod

Name: Setuid and Setgid file bit manipulation in a Kubernetes pod
