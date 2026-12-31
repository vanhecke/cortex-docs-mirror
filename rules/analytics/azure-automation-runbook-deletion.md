# Azure Automation Runbook Deletion
Sev: Informational
Tactic: Impact (TA0040); Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Service Stop (T1489)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-automation-runbook-deletion

## Description

An Azure Automation runbook was deleted. This could disrupt business automation processes or remove a malicious runbook that was part of an attack.

## Attacker's goals

Stop business services.

## Investigative actions

Check which runbook was deleted and whether it is malicious or valid.
