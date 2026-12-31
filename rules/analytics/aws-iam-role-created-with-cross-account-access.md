# AWS IAM Role Created with Cross-Account Access
Sev: Low
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003); Account Manipulation (T1098)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-iam-role-created-with-cross-account-access

## Description

A cloud identity has created a new IAM role with trust policy that allows external AWS account access.

## Attacker's goals

Obtaining persistency by assuming a role in the target's environment.

## Investigative actions

Investigate any unusual activity originating from the suspected identity. Investigate any unusual activity performed in the assumed role sessions when originating from the allowed added accounts. Validate the legitimacy of the AWS accounts that were allowed external access.

## Variations (fields that differ from the rule above)

### AWS IAM Role Created with Cross-Account Access using CloudFormation
Sev: Informational
