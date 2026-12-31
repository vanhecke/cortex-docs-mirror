# Azure storage account cross-tenant object replication was enabled
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Stealth Tactics, Cloud Data Asset Exfiltration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/azure-storage-account-cross-tenant-object-replication-was-enabled

## Description

Azure cross-tenant object replication in a storage account was enabled.

## Attacker's goals

Enable unauthorized data transfer to an external or attacker-controlled environment. Establish a persistent channel for ongoing data exfiltration. Conceal malicious activity by utilizing legitimate cross-tenant object replication functionality.

## Investigative actions

Confirm that the identity intended to enable cross-tenant replication. Follow further actions done by the identity. Monitor the storage account for other suspicious activities.

## Variations (fields that differ from the rule above)

### Azure storage account cross-tenant object replication was enabled for the first time in a subscription
Sev: Low

**Description:**
Azure cross-tenant object replication in a storage account was enabled for the first time in a subscription.
