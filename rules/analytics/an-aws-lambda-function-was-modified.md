# An AWS Lambda function was modified
Sev: Informational
Tactic: Execution (TA0002)
Tech: Serverless Execution (T1648)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-lambda-function-was-modified

## Description

An AWS Lambda function was modified.

## Attacker's goals

Modification of Lambda functions may provide attackers access to run code against cloud environments.

## Investigative actions

Check what modifications were made to the AWS Lambda function.
