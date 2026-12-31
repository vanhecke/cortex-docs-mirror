# IAM role-attached managed policies were listed
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery: Cloud Account (T1087.004)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/iam-role-attached-managed-policies-were-listed

## Description

AWS IAM managed policies that are attached to a role were listed.

## Attacker's goals

Identify users and roles in a cloud environment to find privileged accounts for further exploitation.

## Investigative actions

Determine which managed policies were listed.* Investigate any suspicious activities related to the identity and the role.
