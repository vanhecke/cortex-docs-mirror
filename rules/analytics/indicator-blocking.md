# Indicator blocking
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/indicator-blocking

## Description

Auditing or logging configuration changes on Linux host.

## Attacker's goals

Impairing host defenses.

## Investigative actions

[shared B0248]

## Variations (fields that differ from the rule above)

### Indicator blocking in a Kubernetes pod
Sev: Low
