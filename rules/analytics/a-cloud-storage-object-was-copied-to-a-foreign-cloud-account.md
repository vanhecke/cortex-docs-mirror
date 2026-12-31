# A cloud storage object was copied to a foreign cloud account
Sev: Medium
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log; Azure Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Exfiltration, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-cloud-storage-object-was-copied-to-a-foreign-cloud-account

## Description

A cloud storage object was copied or moved to a foreign cloud storage account. The destination account was either not monitored or not seen within your tenant for the last 30 days.

## Attacker's goals

Exfiltrate data to a foreign account.

## Investigative actions

Check the legitimacy of the copy operation. Review further actions performed by the identity.

## Variations (fields that differ from the rule above)

### A cloud storage object from a sensitive bucket was copied to a foreign cloud account from a production account
Sev: High

**Description:**
A cloud storage object was copied or moved to a foreign cloud storage account from a production account. The destination account was either not monitored or not seen within your tenant for the last 30 days.

### A cloud storage object was copied to a foreign cloud account from a production account

**Description:**
A cloud storage object was copied or moved to a foreign cloud storage account from a production account. The destination account was either not monitored or not seen within your tenant for the last 30 days.
