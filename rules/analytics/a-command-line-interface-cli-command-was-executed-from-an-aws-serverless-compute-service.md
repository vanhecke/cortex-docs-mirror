# A Command Line Interface (CLI) command was executed from an AWS serverless compute service
Sev: Low
Tactic: Initial Access (TA0001); Credential Access (TA0006); Execution (TA0002)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Steal Application Access Token (T1528); Unsecured Credentials (T1552); Command and Scripting Interpreter: Cloud API (T1059.009)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud Serverless Function Credentials Theft Analytics, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-command-line-interface-cli-command-was-executed-from-an-aws-serverless-compute-service

## Description

AWS serverless compute service token was used to execute a Command Line Interface (CLI) command. This may indicate token theft due to the nature of serverless compute.

## Attacker's goals

Exfiltrate serverless token and abuse it.

## Investigative actions

Verify whether the serverless-attached identity's credentials were intentionally used in CLI. Check what CLI commands were executed using the serverless attached token. Check if the suspected serverless function is compromised.

## Variations (fields that differ from the rule above)

### A Command Line Interface (AWS-CLI) command was executed from an AWS serverless compute service
Sev: Informational

### Unusual Command Line Interface (CLI) command was executed from an AWS serverless compute service
