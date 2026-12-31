# An RDS snapshot containing sensitive data was exported
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-rds-snapshot-containing-sensitive-data-was-exported

## Description

An RDS snapshot containing sensitive data was exported to an S3 bucket.

## Attacker's goals

Exfiltrate data to an unknown bucket.

## Investigative actions

Check the legitimacy of the destination bucket. Review further logs for the source RDS instance. Review further actions performed by the identity.
