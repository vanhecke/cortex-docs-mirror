# Object versioning was disabled

ID: analytics/object-versioning-was-disabled
Severity: Informational
Type: analytics_bioc
MITRE: Inhibit System Recovery (T1490)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response

Object versioning of a cloud storage resource was disabled.

## Goal

Impair the ability of the cloud environment to recover in disaster scenarios.

## Response

Confirm that the identity intended to disable the resource versioning. Follow further actions done by the identity. Monitor this resource for other suspicious activities.

## Variation 1: Object versioning was disabled on a previously compliant cloud storage account

Name: Object versioning was disabled on a previously compliant cloud storage account
Severity: Low

## Variation 2: Object versioning was disabled on a previously compliant S3 bucket

Name: Object versioning was disabled on a previously compliant S3 bucket
Severity: Low

## Variation 3: Object versioning was disabled by an unusual identity

Name: Object versioning was disabled by an unusual identity
Description: Cloud storage versioning was disabled/suspended by an unusual identity.
