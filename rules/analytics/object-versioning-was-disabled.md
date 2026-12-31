# Object versioning was disabled
Sev: Informational
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: AWS Audit Log; Azure Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/object-versioning-was-disabled

## Description

Object versioning of a cloud storage resource was disabled.

## Attacker's goals

Impair the ability of the cloud environment to recover in disaster scenarios.

## Investigative actions

Confirm that the identity intended to disable the resource versioning. Follow further actions done by the identity. Monitor this resource for other suspicious activities.

## Variations (fields that differ from the rule above)

### Object versioning was disabled on a previously compliant cloud storage account
Sev: Low

### Object versioning was disabled on a previously compliant S3 bucket
Sev: Low

### Object versioning was disabled by an unusual identity

**Description:**
Cloud storage versioning was disabled/suspended by an unusual identity.
