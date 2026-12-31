# Disable encryption operations
Sev: Low
Tactic: Impact (TA0040)
Tech: Data Manipulation (T1565)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Protection Tampering, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/disable-encryption-operations

## Description

Encryption was disabled on the servers that host EC2 instances, both for data-at-rest and data-in-transit.

## Attacker's goals

Decrypt sensitive data host on EC2 instance, this may be a step in a flow for data exfiltration.

## Investigative actions

Check if Identity intended to disable the encryption.
