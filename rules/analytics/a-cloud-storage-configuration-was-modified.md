# A cloud storage configuration was modified

ID: analytics/a-cloud-storage-configuration-was-modified
Severity: Informational
Type: analytics_bioc
MITRE: Modify Cloud Compute Infrastructure (T1578)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Public Exposure, Cloud Data Asset Configuration, Data Detection & Response

A cloud storage configuration was modified.

## Goal

An attacker may use this API to grant storage access permission.

## Response

Check if the identity intended to modify the storage configuration. Check if the identity performed additional malicious operations in the cloud environment.
