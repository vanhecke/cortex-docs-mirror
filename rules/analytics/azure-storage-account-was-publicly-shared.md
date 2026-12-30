# Azure storage account was publicly shared

ID: analytics/azure-storage-account-was-publicly-shared
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Data Asset Public Exposure, Data Detection & Response

Azure Storage Account network permissions modified to public, exposing data to any network and unauthorized identities.

## Goal

Attackers want to maintain indirect control over the resource. Attackers intend to allow public access, making it harder to detect future activity. Attackers are constantly monitoring for public assets to steal sensitive information.

## Response

Check if the storage account should be accessed from all networks. Disable public network access if needed. Check if the identity performed additional malicious activity and restrict permissions for the identity if required.
