# IAM policy default version was changed
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iam-policy-default-version-was-changed

## Description

A cloud identity set the specified version of an AWS IAM policy as the policy's default.

## Attacker's goals

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Investigative actions

[shared B0247]
