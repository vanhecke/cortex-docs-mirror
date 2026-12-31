# Cloud compute volume creation attempt
Sev: Informational
Tactic: Collection (TA0009); Defense Impairment (TA0112)
Tech: Modify Cloud Compute Infrastructure (T1578); Data from Cloud Storage (T1530)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-compute-volume-creation-attempt

## Description

An attempt was made to create an EBS volume.

## Attacker's goals

Exfiltrate sensitive data stored on snapshots.

## Investigative actions

Review recent activity related to the identity, the created volume and the cloud snapshot.

## Variations (fields that differ from the rule above)

### Cloud compute volume creation attempt using Cloud Formation or Terraform
