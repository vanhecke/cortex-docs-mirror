# A compressed file was exfiltrated over SSH

ID: analytics/a-compressed-file-was-exfiltrated-over-ssh
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Exfiltration of a compressed file over SSH.

## Goal

Attackers may try to exfiltrate data over encrypted network protocol.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: A compressed file was exfiltrated over SSH from a Kubernetes pod

Name: A compressed file was exfiltrated over SSH from a Kubernetes pod
