# Cloud storage automatic backup disabled

ID: analytics/cloud-storage-automatic-backup-disabled
Severity: Informational
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response

Automatic backup of a cloud storage resource was disabled.

## Goal

Impair built-in protection of the cloud environment. This action may be a preliminary action before deleting the cloud resource itself.

## Response

Confirm that the identity intended to disable automatic backup on this resource. Follow further actions done by the identity. Monitor this resource for other suspicious activities.

## Variation 1: Cloud storage automatic backup disabled from a CLI

Name: Cloud storage automatic backup disabled from a CLI
Description: Automatic backup of a cloud storage resource was disabled from a CLI.
