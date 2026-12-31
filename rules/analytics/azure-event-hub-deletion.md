# Azure Event Hub Deletion
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-event-hub-deletion

## Description

An Azure event hub was deleted. An attacker might use this technique to evade detection.

## Attacker's goals

Evade detection.

## Investigative actions

Check what actions were taken by the identity that deleted the event hub.
