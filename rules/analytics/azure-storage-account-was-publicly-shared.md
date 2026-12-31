# Azure storage account was publicly shared
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Public Exposure, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/azure-storage-account-was-publicly-shared

## Description

Azure Storage Account network permissions modified to public, exposing data to any network and unauthorized identities.

## Attacker's goals

Attackers want to maintain indirect control over the resource. Attackers intend to allow public access, making it harder to detect future activity. Attackers are constantly monitoring for public assets to steal sensitive information.

## Investigative actions

Check if the storage account should be accessed from all networks. Disable public network access if needed. Check if the identity performed additional malicious activity and restrict permissions for the identity if required.
