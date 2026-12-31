# GCP administrative role granted to a cloud identity
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gcp-administrative-role-granted-to-a-cloud-identity

## Description

A cloud identity granted an administrative IAM role to another identity.

## Attacker's goals

Maintain persistent access or escalate privileges within cloud environment.

## Investigative actions

Verify which permissions were granted to the identity.
