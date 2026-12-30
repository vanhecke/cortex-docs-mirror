# Installation of a new System-V service

ID: analytics/installation-of-a-new-system-v-service
Severity: Low
Type: analytics_bioc
MITRE: Create or Modify System Process: Systemd Service (T1543.002)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Installation of a new System-V service.

## Goal

Attackers may create systemd services to run malicious payloads.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Installation of a new System-V service in a Kubernetes pod

Name: Installation of a new System-V service in a Kubernetes pod
