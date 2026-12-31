# Cloud storage delete protection disabled
Sev: Informational
Tactic: Impact (TA0040)
Tech: Inhibit System Recovery (T1490)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Cloud Data Asset Protection Tampering, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-storage-delete-protection-disabled

## Description

Delete protection of a cloud storage resource was disabled.

## Attacker's goals

Impair built-in protection of the cloud environment. This action may be a preliminary action before deleting the cloud resource itself.

## Investigative actions

Confirm that the identity intended to disable deletion protection on this resource. Follow further actions done by the identity. Monitor this resource for other suspicious activities.

## Variations (fields that differ from the rule above)

### Cloud storage delete protection disabled by an unusual identity

**Description:**
Delete protection of a cloud storage resource was disabled by an unusual identity.
