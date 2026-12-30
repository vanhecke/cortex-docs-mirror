# Indicator blocking

ID: analytics/indicator-blocking
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Auditing or logging configuration changes on Linux host.

## Goal

Impairing host defenses.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Indicator blocking in a Kubernetes pod

Name: Indicator blocking in a Kubernetes pod
Severity: Low
