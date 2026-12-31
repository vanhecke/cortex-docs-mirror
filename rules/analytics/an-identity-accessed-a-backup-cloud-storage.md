# An identity accessed a backup cloud storage
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data from Cloud Storage (T1530); Automated Exfiltration (T1020)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-identity-accessed-a-backup-cloud-storage

## Description

An identity accessed a backup cloud storage.

## Attacker's goals

Exfiltrate data from the cloud environment.

## Investigative actions

Check the identity which invoked the operation. Check the accessed resource and verify it doesn't contain sensitive data.

## Variations (fields that differ from the rule above)

### An identity accessed a backup cloud storage which wasn't read recently
Sev: Low
