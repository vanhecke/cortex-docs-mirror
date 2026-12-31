# An identity accessed a cloud storage for the first time
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data from Cloud Storage (T1530); Automated Exfiltration (T1020)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-identity-accessed-a-cloud-storage-for-the-first-time

## Description

An identity accessed a cloud storage resource for the first time.

## Attacker's goals

Exfiltrate data from the cloud environment.

## Investigative actions

Review the identity that invoked the operation. Verify the accessed resource and ensure it does not contain sensitive data.
