# An identity initiated a download of multiple cloud objects

ID: analytics/an-identity-initiated-a-download-of-multiple-cloud-objects
Severity: Informational
Type: analytics
MITRE: Data from Cloud Storage (T1530), Transfer Data to Cloud Account (T1537)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration

An identity initiated a download of multiple cloud objects. This might be an indication for an adversary trying to exfiltrate data from cloud storage.

## Goal

Exfiltrate data from the cloud environment.

## Response

Check the identity which invoked the operations. Check the accessed resource and verify it doesn't contain sensitive data.

## Variation 1: An identity initiated a download of multiple cloud objects in large volume compared to the project's usual volume

Name: An identity initiated a download of multiple cloud objects in large volume compared to the project's usual volume
Severity: Medium
Description: An identity initiated a download of multiple cloud objects. This might be an indication for an adversary trying to exfiltrate data from cloud storage. This large volume of downloaded cloud storage operations has not been in this project for the last 30 days.

## Variation 2: An identity initiated a download of multiple cloud objects in large volume compared to the bucket's usual volume

Name: An identity initiated a download of multiple cloud objects in large volume compared to the bucket's usual volume
Severity: Low
Description: An identity initiated a download of multiple cloud objects. This might be an indication for an adversary trying to exfiltrate data from cloud storage. This large volume of downloaded cloud storage operations has not been seen in this bucket for the last 30 days.
