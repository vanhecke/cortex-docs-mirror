# Azure Blob Container Access Level Modification

ID: analytics/azure-blob-container-access-level-modification
Severity: Low
Type: analytics_bioc
MITRE: File and Directory Permissions Modification (T1222)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Data Asset Configuration, Data Detection & Response

Access level modification for a blob container, this action might be dangerous as sensitive data can be exposed.

## Goal

Access restricted data.

## Response

Check if and which data was exposed after the access level modification.
