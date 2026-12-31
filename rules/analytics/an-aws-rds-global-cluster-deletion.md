# An AWS RDS Global Cluster Deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-aws-rds-global-cluster-deletion

## Description

An AWS RDS global cluster was deleted.

## Attacker's goals

Destruction of data.

## Investigative actions

Check for existing backups for the deleted cluster. Check if a secondary cluster exists, which was detached before the global deletion.
