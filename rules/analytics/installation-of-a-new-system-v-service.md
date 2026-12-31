# Installation of a new System-V service
Sev: Low
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Create or Modify System Process: Systemd Service (T1543.002)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/installation-of-a-new-system-v-service

## Description

Installation of a new System-V service.

## Attacker's goals

Attackers may create systemd services to run malicious payloads.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Installation of a new System-V service in a Kubernetes pod
