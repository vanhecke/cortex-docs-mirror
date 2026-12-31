# An Azure Kubernetes Service Account was modified or deleted
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-azure-kubernetes-service-account-was-modified-or-deleted

## Description

An Azure Kubernetes Service Account was modified or deleted.

## Attacker's goals

Gain access to privileged resources using Kubernetes Service Account.

## Investigative actions

Verify whether the identity should be making this action.* Check the Kubernetes cluster for any suspicious activity initiated by the identity.* Check if any other service accounts have been modified or deleted.
