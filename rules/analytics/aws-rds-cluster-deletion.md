# AWS RDS cluster deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-rds-cluster-deletion

## Description

A previously provisioned DB cluster (RDS) was deleted. When a DB cluster is being deleted, all automated backups for that DB cluster are deleted and can't be recovered.

## Attacker's goals

Destruction of data.

## Investigative actions

Check which cluster was deleted. Check if there are any manual backups for that cluster (as they are not affected by this action).
