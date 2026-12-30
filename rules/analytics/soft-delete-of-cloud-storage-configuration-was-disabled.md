# Soft delete of cloud storage configuration was disabled

ID: analytics/soft-delete-of-cloud-storage-configuration-was-disabled
Severity: Informational
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Cloud Data Asset Configuration, Data Detection & Response

A Soft Delete configuration was disabled on a cloud storage account. Soft delete allows a deletion of a blob or a container to be restored. Disabling it will impair the ability of the cloud environment to recover in disaster scenarios.

## Goal

Impair the ability of the cloud environment to recover in disaster scenarios.

## Response

Check if the identity intended to disable soft delete for this storage account. Check if the identity performed additional malicious operations in the cloud environment.

## Variation 1: Soft delete was disabled on a previously compliant cloud storage account

Name: Soft delete was disabled on a previously compliant cloud storage account
Severity: Low
