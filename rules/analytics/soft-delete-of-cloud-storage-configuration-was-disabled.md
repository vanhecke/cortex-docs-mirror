# Soft delete of cloud storage configuration was disabled
Sev: Informational
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/soft-delete-of-cloud-storage-configuration-was-disabled

## Description

A Soft Delete configuration was disabled on a cloud storage account. Soft delete allows a deletion of a blob or a container to be restored. Disabling it will impair the ability of the cloud environment to recover in disaster scenarios.

## Attacker's goals

Impair the ability of the cloud environment to recover in disaster scenarios.

## Investigative actions

Check if the identity intended to disable soft delete for this storage account. Check if the identity performed additional malicious operations in the cloud environment.

## Variations (fields that differ from the rule above)

### Soft delete was disabled on a previously compliant cloud storage account
Sev: Low
