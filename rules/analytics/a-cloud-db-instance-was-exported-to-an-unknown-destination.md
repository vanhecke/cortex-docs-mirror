# A Cloud DB instance was exported to an unknown destination
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-cloud-db-instance-was-exported-to-an-unknown-destination

## Description

A Cloud DB instance was exported to a foreign storage destination. The destination storage has not been seen in the organization in the last 30 days.

## Attacker's goals

Exfiltrate sensitive database content to an external or attacker-controlled bucket.

## Investigative actions

Verify if the destination bucket is authorized for data export. Investigate the identity performing the action for unusual behavior or lack of authorization. Assess the sensitivity of the data within the source Cloud DB instance to determine impact.
