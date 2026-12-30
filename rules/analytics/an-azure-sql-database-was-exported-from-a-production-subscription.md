# An Azure SQL database was exported from a production subscription

ID: analytics/an-azure-sql-database-was-exported-from-a-production-subscription
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration

An Azure SQL database export was initiated. The database was exported from a production subscription.

## Goal

Exfiltrate data to an unknown bucket.

## Response

Check the legitimacy of the referenced destination bucket. Review further logs for the source SQL instance. Review further actions performed by the identity.
