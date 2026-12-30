# An AWS Lambda Function was created

ID: analytics/an-aws-lambda-function-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Serverless Execution (T1648), Scheduled Task/Job: Scheduled Task (T1053.005)
Tactics: Execution (TA0002), Persistence (TA0003)
Data sources: AWS Audit Log
Modules: Cloud

An AWS Lambda Function was created.

## Goal

Execute malicious code on AWS using Lambda functions.* Maintain persistence on AWS Lambda by creating or invoking Lambda functions.

## Response

Identify the Lambda function that was created and analyze its code for any malicious activity.
