# Cloud resource logging was disabled
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/cloud-resource-logging-was-disabled

## Description

Cloud resource logging was disabled.

## Attacker's goals

Avoiding detection of their activities by limiting the amount of data collected. This action may be preliminary to resource deletion or data exhilaration from the resource. Setting the stage for further attacks, like a Ransomware Attack.

## Investigative actions

Confirm that the identity intended to disable logging on this resource. Follow further actions done by the identity. Monitor other (non-disabled) activity logs related to this resource.

## Variations (fields that differ from the rule above)

### Cloud resource logging was disabled - failed attempt
Sev: Informational

**Description:**
A failed attempt to disable cloud resource logging.

### Cloud resource logging was disabled on an Azure DB/storage resource
Sev: Informational

**Description:**
Cloud resource logging was disabled on a DB/storage resource.

### Cloud resource logging was disabled on a GCP DB/storage resource

**Description:**
Cloud resource logging was disabled on a DB/storage resource.
