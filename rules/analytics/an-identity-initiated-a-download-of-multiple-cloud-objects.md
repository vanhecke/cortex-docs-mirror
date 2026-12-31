# An identity initiated a download of multiple cloud objects
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data from Cloud Storage (T1530); Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-identity-initiated-a-download-of-multiple-cloud-objects

## Description

An identity initiated a download of multiple cloud objects. This might be an indication for an adversary trying to exfiltrate data from cloud storage.

## Attacker's goals

Exfiltrate data from the cloud environment.

## Investigative actions

Check the identity which invoked the operations. Check the accessed resource and verify it doesn't contain sensitive data.

## Variations (fields that differ from the rule above)

### An identity initiated a download of multiple cloud objects in large volume compared to the project's usual volume
Sev: Medium

**Description:**
An identity initiated a download of multiple cloud objects. This might be an indication for an adversary trying to exfiltrate data from cloud storage. This large volume of downloaded cloud storage operations has not been in this project for the last 30 days.

### An identity initiated a download of multiple cloud objects in large volume compared to the bucket's usual volume
Sev: Low

**Description:**
An identity initiated a download of multiple cloud objects. This might be an indication for an adversary trying to exfiltrate data from cloud storage. This large volume of downloaded cloud storage operations has not been seen in this bucket for the last 30 days.
