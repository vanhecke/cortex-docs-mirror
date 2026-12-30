# Cloud resource logging was disabled

ID: analytics/cloud-resource-logging-was-disabled
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response

Cloud resource logging was disabled.

## Goal

Avoiding detection of their activities by limiting the amount of data collected. This action may be preliminary to resource deletion or data exhilaration from the resource. Setting the stage for further attacks, like a Ransomware Attack.

## Response

Confirm that the identity intended to disable logging on this resource. Follow further actions done by the identity. Monitor other (non-disabled) activity logs related to this resource.

## Variation 1: Cloud resource logging was disabled - failed attempt

Name: Cloud resource logging was disabled - failed attempt
Severity: Informational
Description: A failed attempt to disable cloud resource logging.

## Variation 2: Cloud resource logging was disabled on an Azure DB/storage resource

Name: Cloud resource logging was disabled on an Azure DB/storage resource
Severity: Informational
Description: Cloud resource logging was disabled on a DB/storage resource.

## Variation 3: Cloud resource logging was disabled on a GCP DB/storage resource

Name: Cloud resource logging was disabled on a GCP DB/storage resource
Description: Cloud resource logging was disabled on a DB/storage resource.
