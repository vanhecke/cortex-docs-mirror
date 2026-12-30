# Unusual AWS CLI/SDK activity

ID: analytics/unusual-aws-cli-sdk-activity
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: Cloud API (T1059.009)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity invoked an API using AWS CLI/SDK for the first time.

## Goal

Abuse cloud APIs to execute malicious commands.

## Response

Investigate any unusual activity originating from the suspected identity.
