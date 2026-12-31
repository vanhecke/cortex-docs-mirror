# A Command Line Interface (CLI) command was executed from a GCP serverless compute service
Sev: Low
Tactic: Initial Access (TA0001); Credential Access (TA0006)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Steal Application Access Token (T1528); Unsecured Credentials (T1552)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Cloud Serverless Function Credentials Theft Analytics, Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-command-line-interface-cli-command-was-executed-from-a-gcp-serverless-compute-service

## Description

A GCP serverless compute service token was used to execute a Command Line Interface (CLI) command.

## Attacker's goals

Exfiltrate serverless token and abuse it.

## Investigative actions

Verify whether the serverless-attached identity's credentials were intentionally used in CLI. Check what CLI commands were executed using the serverless attached token. Check if the suspected serverless function is compromised.

## Variations (fields that differ from the rule above)

### Suspicious Command Line Interface (CLI) command was executed from a GCP Cloud Build service

### Suspicious Command Line Interface (CLI) command was executed from a GCP serverless compute service
Sev: Informational

### A Command Line Interface (CLI) command was executed from a GCP Cloud Build service

### Unusual Command Line Interface (CLI) command was executed from a GCP serverless compute service
Sev: Medium
