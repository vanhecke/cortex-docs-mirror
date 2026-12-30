# Kubernetes secrets enumeration for the first time

ID: analytics/kubernetes-secrets-enumeration-for-the-first-time
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Container API (T1552.007)
Tactics: Credential Access (TA0006)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes Credentials Theft Analytics

An identity listed Kubernetes secrets for the first time.

## Goal

Enumerate secrets on a Kubernetes cluster to discover sensitive credentials.

## Response

Check if {identity_name} should have permissions to list Kubernetes secrets. The event was originated from {caller_ip} using {user_agent}. review the RBAC role bindings for {identity_name} and restrict secret listing permissions if not required. Check if {identity_name} subsequently accessed any specific secrets after the enumeration.

## Variation 1: Kubernetes secrets enumeration across all namespaces

Name: Kubernetes secrets enumeration across all namespaces
Severity: Low
