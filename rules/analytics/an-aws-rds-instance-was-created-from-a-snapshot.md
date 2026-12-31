# An AWS RDS instance was created from a snapshot
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Stealth Tactics, Cloud Data Asset Configuration, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-rds-instance-was-created-from-a-snapshot

## Description

A new AWS RDS instance was created from a publicly available RDS snapshot.

## Attacker's goals

Gain access to the RDS instance.* Access confidential data stored in the RDS instance.

## Investigative actions

Check the RDS instance status in the AWS console. Verify if the instance is publicly accessible.
