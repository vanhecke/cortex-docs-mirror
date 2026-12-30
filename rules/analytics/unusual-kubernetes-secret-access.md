# Unusual Kubernetes secret access

ID: analytics/unusual-kubernetes-secret-access
Severity: Low
Type: analytics_bioc
MITRE: Unsecured Credentials: Container API (T1552.007)
Tactics: Credential Access (TA0006)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes Credentials Theft Analytics

Suspicious Kubernetes secret access.

## Goal

Access sensitive data on Kubernetes cluster.

## Response

Check if {identity_name} should access any Kubernetes secrets and restrict permissions if needed. The event was originated from {caller_ip} using {user_agent}.
