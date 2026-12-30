# Azure Storage Account key generated

ID: analytics/azure-storage-account-key-generated
Severity: Informational
Type: analytics_bioc
MITRE: Steal Application Access Token (T1528)
Tactics: Credential Access (TA0006)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response

Azure storage access keys rotation, might affect services/applications depended on the key set.

## Goal

Exfiltrate information or damage critical services.

## Response

Check what actions were made by the users a few hours prior/after to the generation operation. Which actions were taken using the newly generated access keys.
