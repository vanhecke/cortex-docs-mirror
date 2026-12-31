# IAM inline policy was added to user
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iam-inline-policy-was-added-to-user

## Description

A cloud identity added an AWS IAM inline policy to an IAM user.

## Attacker's goals

Add additional cloud roles or permissions to maintain persistent access or escalate permissions.

## Investigative actions

[shared B0247]

## Variations (fields that differ from the rule above)

### IAM inline admin policy was added to user
Sev: Medium

**Description:**
A cloud identity added an AWS IAM inline admin policy to an IAM user.

### Suspicious addition of an IAM inline policy to a user
Sev: Medium

**Description:**
An AWS IAM inline policy was added to an IAM user by an identity performing suspicious activity.

### IAM inline policy was added to user with anomalous indicators
Sev: Medium
