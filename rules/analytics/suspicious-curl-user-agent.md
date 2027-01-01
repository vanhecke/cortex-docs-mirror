# Suspicious curl user agent
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: Web Protocols (T1071.001)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-curl-user-agent

## Description

Suspicious user agent provided to curl command.

## Attacker's goals

Impairing host defenses.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### Suspicious curl user agent from within a Kubernetes Pod
Sev: Low
