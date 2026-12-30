# Kubernetes secret enumeration activity

ID: analytics/kubernetes-secret-enumeration-activity
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Container API (T1552.007)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Kubernetes Credentials Theft Analytics

Kubectl secret enumeration command was executed.

## Goal

Attackers may gather sensitive information within a container environment.

## Response

Check whether the executing process is performed by authorized identity and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Kubernetes secret describe activity from a Kubernetes Pod

Name: Kubernetes secret describe activity from a Kubernetes Pod
Severity: Medium

## Variation 2: Kubernetes secret value extraction activity from a Kubernetes pod

Name: Kubernetes secret value extraction activity from a Kubernetes pod
Severity: Medium

## Variation 3: Kubernetes secret enumeration activity from a Kubernetes Pod

Name: Kubernetes secret enumeration activity from a Kubernetes Pod
Severity: Medium

## Variation 4: Kubernetes secret enumeration activity from a host

Name: Kubernetes secret enumeration activity from a host
Severity: Low

## Variation 5: Kubernetes secret value extraction activity

Name: Kubernetes secret value extraction activity
