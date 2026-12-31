# AWS Lambda Cross-Account sensitive permissions configured
Sev: Low
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Roles (T1098.003); Account Manipulation (T1098)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-lambda-cross-account-sensitive-permissions-configured

## Description

A cloud identity has granted external AWS account sensitive permissions to a Lambda function.

## Attacker's goals

Obtaining persistency by using a Lambda function in the target's environment as a backdoor.

## Investigative actions

Investigate any unusual activity originating from the suspected identity. Investigate any unusual Lambda functions related operations originating from the allowed added accounts. Validate the legitimacy of the AWS accounts that were allowed external access.

## Variations (fields that differ from the rule above)

### AWS Lambda public sensitive permissions configured
Sev: Medium

**Description:**
A cloud identity has granted public sensitive permissions to a Lambda function.

### AWS Lambda public permissions configured

**Description:**
A cloud identity has granted public permissions to a Lambda function.

### AWS Lambda Cross-Account permissions configured
Sev: Informational

**Description:**
A cloud identity has granted an external AWS account permissions to a Lambda function.
