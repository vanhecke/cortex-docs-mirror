# Aurora DB cluster stopped
Sev: Informational
Tactic: Impact (TA0040)
Tech: Service Stop (T1489)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Disaster Recovery Risks, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aurora-db-cluster-stopped

## Description

An Aurora DB cluster (RDS) was stopped.

## Attacker's goals

This may assist an attacker to exfiltrate sensitive information.

## Investigative actions

Check if the identity intended to stop the cluster. Check if this DB contains sensitive information. Check encryption for the DB cluster (at rest).
