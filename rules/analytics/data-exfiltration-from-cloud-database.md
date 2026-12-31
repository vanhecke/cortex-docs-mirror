# Data exfiltration from cloud database
Sev: Low
Tactic: Exfiltration (TA0010); Collection (TA0009)
Tech: Data from Cloud Storage (T1530); Automated Exfiltration (T1020)
ReqData: Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/data-exfiltration-from-cloud-database

## Description

An identity tries to exfiltrate data from cloud database, as indicated by multiple signals.

## Attacker's goals

Exfiltrate data from the cloud environment.

## Investigative actions

Check the identity which invoked the operation.

## Variations (fields that differ from the rule above)

### Data exfiltration from cloud database containing sensitive data from a production account toa foreign account
Sev: High

### Suspicious data exfiltration from cloud database
Sev: High
