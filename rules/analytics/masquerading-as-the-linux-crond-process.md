# Masquerading as the Linux crond process

ID: analytics/masquerading-as-the-linux-crond-process
Severity: Low
Type: analytics_bioc
MITRE: Masquerading: Masquerade Task or Service (T1036.004)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Copies a file and renames it as crond.

## Goal

Attackers may masquerade as the crond executable.

## Response

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variation 1: Masquerading as the Linux crond process from a Kubernetes pod

Name: Masquerading as the Linux crond process from a Kubernetes pod
