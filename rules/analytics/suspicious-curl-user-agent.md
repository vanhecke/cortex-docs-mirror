# Suspicious curl user agent

ID: analytics/suspicious-curl-user-agent
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol: Web Protocols (T1071.001)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

Suspicious user agent provided to curl command.

## Goal

Impairing host defenses.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Suspicious curl user agent from within a Kubernetes Pod

Name: Suspicious curl user agent from within a Kubernetes Pod
Severity: Low
