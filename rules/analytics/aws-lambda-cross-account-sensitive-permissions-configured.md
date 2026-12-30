# AWS Lambda Cross-Account sensitive permissions configured

ID: analytics/aws-lambda-cross-account-sensitive-permissions-configured
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Roles (T1098.003), Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity has granted external AWS account sensitive permissions to a Lambda function.

## Goal

Obtaining persistency by using a Lambda function in the target's environment as a backdoor.

## Response

Investigate any unusual activity originating from the suspected identity. Investigate any unusual Lambda functions related operations originating from the allowed added accounts. Validate the legitimacy of the AWS accounts that were allowed external access.

## Variation 1: AWS Lambda public sensitive permissions configured

Name: AWS Lambda public sensitive permissions configured
Severity: Medium
Description: A cloud identity has granted public sensitive permissions to a Lambda function.

## Variation 2: AWS Lambda public permissions configured

Name: AWS Lambda public permissions configured
Description: A cloud identity has granted public permissions to a Lambda function.

## Variation 3: AWS Lambda Cross-Account permissions configured

Name: AWS Lambda Cross-Account permissions configured
Severity: Informational
Description: A cloud identity has granted an external AWS account permissions to a Lambda function.
