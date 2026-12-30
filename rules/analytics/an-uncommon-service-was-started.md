# An uncommon service was started

ID: analytics/an-uncommon-service-was-started
Severity: Low
Type: analytics_bioc
MITRE: Create or Modify System Process: Systemd Service (T1543.002)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

An uncommon service was started using systemctl or service processes.

## Goal

Attackers may create systemd services to run malicious payloads.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: An uncommon service was started in a Kubernetes pod

Name: An uncommon service was started in a Kubernetes pod
