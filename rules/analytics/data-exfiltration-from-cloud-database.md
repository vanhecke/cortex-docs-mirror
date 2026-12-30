# Data exfiltration from cloud database

ID: analytics/data-exfiltration-from-cloud-database
Severity: Low
Type: analytics
MITRE: Data from Cloud Storage (T1530), Automated Exfiltration (T1020)
Tactics: Exfiltration (TA0010), Collection (TA0009)
Data sources: Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Data Detection & Response

An identity tries to exfiltrate data from cloud database, as indicated by multiple signals.

## Goal

Exfiltrate data from the cloud environment.

## Response

Check the identity which invoked the operation.

## Variation 1: Data exfiltration from cloud database containing sensitive data from a production account toa foreign account

Name: Data exfiltration from cloud database containing sensitive data from a production account toa foreign account
Severity: High

## Variation 2: Suspicious data exfiltration from cloud database

Name: Suspicious data exfiltration from cloud database
Severity: High
