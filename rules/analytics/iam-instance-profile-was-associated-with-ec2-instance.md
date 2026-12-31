# IAM instance profile was associated with EC2 instance
Sev: Informational
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/iam-instance-profile-was-associated-with-ec2-instance

## Description

An AWS IAM instance profile was associated with EC2 instance.

## Attacker's goals

Add additional cloud roles or permissions to maintain persistent access or escalate privileges.

## Investigative actions

Review affected role attributes and permissions.* Investigate any suspicious activities related to the identity and the role.
