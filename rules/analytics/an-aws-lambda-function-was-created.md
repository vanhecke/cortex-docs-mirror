# An AWS Lambda Function was created
Sev: Informational
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Serverless Execution (T1648); Scheduled Task/Job: Scheduled Task (T1053.005)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-lambda-function-was-created

## Description

An AWS Lambda Function was created.

## Attacker's goals

Execute malicious code on AWS using Lambda functions.* Maintain persistence on AWS Lambda by creating or invoking Lambda functions.

## Investigative actions

Identify the Lambda function that was created and analyze its code for any malicious activity.
