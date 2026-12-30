# A cloud storage object was copied to a foreign cloud account

ID: analytics/a-cloud-storage-object-was-copied-to-a-foreign-cloud-account
Severity: Medium
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log, Azure Audit Log
Modules: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Configuration, Data Detection & Response

A cloud storage object was copied or moved to a foreign cloud storage account. The destination account was either not monitored or not seen within your tenant for the last 30 days.

## Goal

Exfiltrate data to a foreign account.

## Response

Check the legitimacy of the copy operation. Review further actions performed by the identity.

## Variation 1: A cloud storage object from a sensitive bucket was copied to a foreign cloud account from a production account

Name: A cloud storage object from a sensitive bucket was copied to a foreign cloud account from a production account
Severity: High
Description: A cloud storage object was copied or moved to a foreign cloud storage account from a production account. The destination account was either not monitored or not seen within your tenant for the last 30 days.

## Variation 2: A cloud storage object was copied to a foreign cloud account from a production account

Name: A cloud storage object was copied to a foreign cloud account from a production account
Description: A cloud storage object was copied or moved to a foreign cloud storage account from a production account. The destination account was either not monitored or not seen within your tenant for the last 30 days.
