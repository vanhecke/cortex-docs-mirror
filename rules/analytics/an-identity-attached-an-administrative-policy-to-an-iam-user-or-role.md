# An identity attached an administrative policy to an IAM user or role
Sev: Informational
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-identity-attached-an-administrative-policy-to-an-iam-user-or-role

## Description

An identity attached an administrative policy to an IAM user or role.

## Attacker's goals

Escalate privileges in cloud environments.

## Investigative actions

Confirm whether this activity was intentional. Check for other API calls that were executed by the identity. Look for any suspicious behavior from the IAM user or role to whom the administrative policy was attached.

## Variations (fields that differ from the rule above)

### An identity attached an administrative policy to itself
Sev: Medium

### An identity failed to attach an administrative policy to an IAM user or role
Sev: Medium

### A suspicious identity attached an administrative policy to an IAM user/role
Sev: Low
