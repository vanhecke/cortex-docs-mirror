# Azure Automation Runbook Deletion

ID: analytics/azure-automation-runbook-deletion
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Service Stop (T1489)
Tactics: Impact (TA0040), Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud

An Azure Automation runbook was deleted. This could disrupt business automation processes or remove a malicious runbook that was part of an attack.

## Goal

Stop business services.

## Response

Check which runbook was deleted and whether it is malicious or valid.
