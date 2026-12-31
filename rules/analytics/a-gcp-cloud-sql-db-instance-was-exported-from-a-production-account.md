# A GCP Cloud SQL DB instance was exported from a production account
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-gcp-cloud-sql-db-instance-was-exported-from-a-production-account

## Description

A GCP Cloud SQL DB instance was exported to a storage bucket. The DB instance was exported from a production account.

## Attacker's goals

Exfiltrate data to an unknown bucket.

## Investigative actions

Check the legitimacy of the referenced destination bucket. Review further logs for the source Cloud DB instance. Review further actions performed by the identity.
