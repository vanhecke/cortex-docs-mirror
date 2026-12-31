# An RDS snapshot was exported to an unknown bucket
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-rds-snapshot-was-exported-to-an-unknown-bucket

## Description

An RDS snapshot was exported to an unknown S3 bucket. The destination bucket has not been seen in your tenant in the last 30 days.

## Attacker's goals

Exfiltrate data to an unknown bucket.

## Investigative actions

Check the legitimacy of the destination bucket. Review further logs for the source RDS instance. Review further actions performed by the identity.

## Variations (fields that differ from the rule above)

### Failed RDS snapshot export attempt to an unknown bucket

**Description:**
A failed attempt to export an RDS snapshot to an unknown bucket.
