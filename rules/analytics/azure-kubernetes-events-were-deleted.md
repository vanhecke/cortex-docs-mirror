# Azure Kubernetes events were deleted
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-kubernetes-events-were-deleted

## Description

Events have been deleted in Azure Kubernetes. This could indicate malicious activity.

## Attacker's goals

Remove evidence or hinder defenses.

## Investigative actions

Look for any suspicious activity initiated by the identity.
