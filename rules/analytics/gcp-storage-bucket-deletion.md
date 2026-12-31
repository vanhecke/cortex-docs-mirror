# GCP Storage Bucket deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/gcp-storage-bucket-deletion

## Description

A GCP bucket was deleted. An attacker might use this technique to destroy business data and its workflows.

## Attacker's goals

Data destruction.

## Investigative actions

Check which data was deleted from the bucket.

## Variations (fields that differ from the rule above)

### First time seen deleting a GCP Storage Bucket containing sensitive data
Sev: Medium

### GCP Storage Bucket containing sensitive data was deleted
Sev: Low
