# An identity created or updated password for an IAM user
Sev: Informational
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-identity-created-or-updated-password-for-an-iam-user

## Description

An identity created or updated an AWS console password for an IAM user.

## Attacker's goals

Escalate privileges, maintain persistence in cloud environments.

## Investigative actions

Verify whether the identity should be making this action. Examine what additional API calls were made by the identity.

## Variations (fields that differ from the rule above)

### A suspicious identity created or updated password for an IAM user
Sev: Low
