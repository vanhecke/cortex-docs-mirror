# A Command Line Interface (CLI) command was executed from an AWS serverless compute service

ID: analytics/a-command-line-interface-cli-command-was-executed-from-an-aws-serverless-compute-service
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Steal Application Access Token (T1528), Unsecured Credentials (T1552), Command and Scripting Interpreter: Cloud API (T1059.009)
Tactics: Initial Access (TA0001), Credential Access (TA0006), Execution (TA0002)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud Serverless Function Credentials Theft Analytics, Non-Human Identity Analytics

AWS serverless compute service token was used to execute a Command Line Interface (CLI) command. This may indicate token theft due to the nature of serverless compute.

## Goal

Exfiltrate serverless token and abuse it.

## Response

Verify whether the serverless-attached identity's credentials were intentionally used in CLI. Check what CLI commands were executed using the serverless attached token. Check if the suspected serverless function is compromised.

## Variation 1: A Command Line Interface (AWS-CLI) command was executed from an AWS serverless compute service

Name: A Command Line Interface (AWS-CLI) command was executed from an AWS serverless compute service
Severity: Informational

## Variation 2: Unusual Command Line Interface (CLI) command was executed from an AWS serverless compute service

Name: Unusual Command Line Interface (CLI) command was executed from an AWS serverless compute service
