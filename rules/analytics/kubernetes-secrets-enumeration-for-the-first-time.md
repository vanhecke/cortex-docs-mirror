# Kubernetes secrets enumeration for the first time
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Container API (T1552.007)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes Credentials Theft Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/kubernetes-secrets-enumeration-for-the-first-time

## Description

An identity listed Kubernetes secrets for the first time.

## Attacker's goals

Enumerate secrets on a Kubernetes cluster to discover sensitive credentials.

## Investigative actions

Check if {identity_name} should have permissions to list Kubernetes secrets. The event was originated from {caller_ip} using {user_agent}. review the RBAC role bindings for {identity_name} and restrict secret listing permissions if not required. Check if {identity_name} subsequently accessed any specific secrets after the enumeration.

## Variations (fields that differ from the rule above)

### Kubernetes secrets enumeration across all namespaces
Sev: Low
