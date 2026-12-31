# IAM User added to an IAM group
Sev: Informational
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iam-user-added-to-an-iam-group

## Description

An IAM user was added to an IAM group.

## Attacker's goals

Add a user to a group to establish persistence or escalate privileges within a cloud account.

## Investigative actions

Identify the identity that executed the API call. Determine which IAM user was added to the group. Evaluate the group's permissions to determine their applicability to the IAM user.
