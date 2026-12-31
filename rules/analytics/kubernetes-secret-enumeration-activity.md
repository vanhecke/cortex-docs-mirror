# Kubernetes secret enumeration activity
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Container API (T1552.007)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/kubernetes-secret-enumeration-activity

## Description

Kubectl secret enumeration command was executed.

## Attacker's goals

Attackers may gather sensitive information within a container environment.

## Investigative actions

Check whether the executing process is performed by authorized identity and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Kubernetes secret describe activity from a Kubernetes Pod
Sev: Medium

### Kubernetes secret value extraction activity from a Kubernetes pod
Sev: Medium

### Kubernetes secret enumeration activity from a Kubernetes Pod
Sev: Medium

### Kubernetes secret enumeration activity from a host
Sev: Low

### Kubernetes secret value extraction activity
