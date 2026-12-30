# Azure storage account blob anonymous access is enabled

ID: analytics/azure-storage-account-blob-anonymous-access-is-enabled
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Privilege Escalation (TA0004), Initial Access (TA0001)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Public Exposure, Data Detection & Response

It is possible to configure anonymous access to blobs within the storage account.

## Goal

The attacker wants to maintain indirect control over the resource. Attackers intend to allow public access, making it harder to detect future activity. Attackers are constantly monitoring for public assets to steal sensitive information.

## Response

Check if the blobs within the storage account should be accessed from all networks. Disable public network access or disable blob anonymous access to storage account if needed. Check if the identity performed additional malicious activity and restrict permissions for the identity if required.
