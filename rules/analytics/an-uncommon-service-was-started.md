# An uncommon service was started
Sev: Low
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Create or Modify System Process: Systemd Service (T1543.002)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-uncommon-service-was-started

## Description

An uncommon service was started using systemctl or service processes.

## Attacker's goals

Attackers may create systemd services to run malicious payloads.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### An uncommon service was started in a Kubernetes pod
