# Azure diagnostic configuration deletion
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Log Tampering Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/azure-diagnostic-configuration-deletion

## Description

An attacker might delete the Azure diagnostic settings to evade detection.

## Attacker's goals

Evade detection.

## Investigative actions

Check the identity and its actions after the deletion action.
