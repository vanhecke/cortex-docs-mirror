# Cloud storage delete protection disabled

ID: analytics/cloud-storage-delete-protection-disabled
Severity: Informational
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response

Delete protection of a cloud storage resource was disabled.

## Goal

Impair built-in protection of the cloud environment. This action may be a preliminary action before deleting the cloud resource itself.

## Response

Confirm that the identity intended to disable deletion protection on this resource. Follow further actions done by the identity. Monitor this resource for other suspicious activities.

## Variation 1: Cloud storage delete protection disabled by an unusual identity

Name: Cloud storage delete protection disabled by an unusual identity
Description: Delete protection of a cloud storage resource was disabled by an unusual identity.
