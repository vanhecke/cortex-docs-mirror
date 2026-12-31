# An unusual read activity of cloud object
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Data from Cloud Storage (T1530); Automated Exfiltration (T1020)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-unusual-read-activity-of-cloud-object

## Description

An identity accessed a cloud object filetype for the first time.

## Attacker's goals

Exfiltrate data from the cloud environment.

## Investigative actions

Check the identity which invoked the operation. Check the accessed resource and verify it doesn't contain sensitive data.
