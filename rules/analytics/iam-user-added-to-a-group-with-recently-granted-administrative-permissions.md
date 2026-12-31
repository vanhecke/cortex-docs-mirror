# IAM user added to a group with recently granted administrative permissions
Sev: Low
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003); Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/iam-user-added-to-a-group-with-recently-granted-administrative-permissions

## Description

A cloud identity granted administrative permissions to an IAM group and added an IAM user to the same group within a short time frame.

## Attacker's goals

Escalate privileges in cloud environments by granting administrative permissions through IAM group membership.

## Investigative actions

Confirm whether granting administrative permissions to the group was intentional. Verify whether the IAM user should be a member of the group. Check for other API calls executed by the identity and by the IAM user added to the group.

## Variations (fields that differ from the rule above)

### Suspicious addition of an IAM user to a group with recently granted administrative permissions
Sev: Medium

**Description:**
An identity performing suspicious activity granted administrative permissions to an IAM group and added an IAM user to the same group within a short time frame.

### An identity added itself to a group with recently granted administrative permissions
Sev: Medium
