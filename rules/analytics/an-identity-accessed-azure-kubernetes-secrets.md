# An identity accessed Azure Kubernetes Secrets
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials In Files (T1552.001)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-identity-accessed-azure-kubernetes-secrets

## Description

An identity has accessed or attempted to access Azure Kubernetes secrets or Config Objects.

## Attacker's goals

Extract Kubernetes secrets to gain access to restricted resources in the cluster.

## Investigative actions

Verify whether the identity should be making this action.* Check for any suspicious activity initiated by the identity.
