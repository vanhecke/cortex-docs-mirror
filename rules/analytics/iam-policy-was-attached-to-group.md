# IAM policy was attached to group
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iam-policy-was-attached-to-group

## Description

A cloud identity attached an AWS IAM policy to an IAM group.

## Attacker's goals

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Investigative actions

[shared B0247]
