# Unusual Kubernetes secret access
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Container API (T1552.007)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes Credentials Theft Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-kubernetes-secret-access

## Description

Suspicious Kubernetes secret access.

## Attacker's goals

Access sensitive data on Kubernetes cluster.

## Investigative actions

Check if {identity_name} should access any Kubernetes secrets and restrict permissions if needed. The event was originated from {caller_ip} using {user_agent}.
