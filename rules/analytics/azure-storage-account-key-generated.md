# Azure Storage Account key generated
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Steal Application Access Token (T1528)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-storage-account-key-generated

## Description

Azure storage access keys rotation, might affect services/applications depended on the key set.

## Attacker's goals

Exfiltrate information or damage critical services.

## Investigative actions

Check what actions were made by the users a few hours prior/after to the generation operation. Which actions were taken using the newly generated access keys.
