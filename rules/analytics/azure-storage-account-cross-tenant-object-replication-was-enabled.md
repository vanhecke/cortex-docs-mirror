# Azure storage account cross-tenant object replication was enabled

ID: analytics/azure-storage-account-cross-tenant-object-replication-was-enabled
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Data Asset Stealth Tactics, Cloud Data Asset Exfiltration, Data Detection & Response

Azure cross-tenant object replication in a storage account was enabled.

## Goal

Enable unauthorized data transfer to an external or attacker-controlled environment. Establish a persistent channel for ongoing data exfiltration. Conceal malicious activity by utilizing legitimate cross-tenant object replication functionality.

## Response

Confirm that the identity intended to enable cross-tenant replication. Follow further actions done by the identity. Monitor the storage account for other suspicious activities.

## Variation 1: Azure storage account cross-tenant object replication was enabled for the first time in a subscription

Name: Azure storage account cross-tenant object replication was enabled for the first time in a subscription
Severity: Low
Description: Azure cross-tenant object replication in a storage account was enabled for the first time in a subscription.
