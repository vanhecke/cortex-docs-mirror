# An Azure SQL database was exported from a production subscription
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-azure-sql-database-was-exported-from-a-production-subscription

## Description

An Azure SQL database export was initiated. The database was exported from a production subscription.

## Attacker's goals

Exfiltrate data to an unknown bucket.

## Investigative actions

Check the legitimacy of the referenced destination bucket. Review further logs for the source SQL instance. Review further actions performed by the identity.
