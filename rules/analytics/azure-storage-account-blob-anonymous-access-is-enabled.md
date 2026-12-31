# Azure storage account blob anonymous access is enabled
Sev: Informational
Tactic: Privilege Escalation (TA0004); Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Public Exposure, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-storage-account-blob-anonymous-access-is-enabled

## Description

It is possible to configure anonymous access to blobs within the storage account.

## Attacker's goals

The attacker wants to maintain indirect control over the resource. Attackers intend to allow public access, making it harder to detect future activity. Attackers are constantly monitoring for public assets to steal sensitive information.

## Investigative actions

Check if the blobs within the storage account should be accessed from all networks. Disable public network access or disable blob anonymous access to storage account if needed. Check if the identity performed additional malicious activity and restrict permissions for the identity if required.
