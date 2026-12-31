# Azure Blob Container Access Level Modification
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: File and Directory Permissions Modification (T1222)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-blob-container-access-level-modification

## Description

Access level modification for a blob container, this action might be dangerous as sensitive data can be exposed.

## Attacker's goals

Access restricted data.

## Investigative actions

Check if and which data was exposed after the access level modification.
