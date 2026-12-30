# A Command Line Interface (CLI) command was executed from a GCP serverless compute service

ID: analytics/a-command-line-interface-cli-command-was-executed-from-a-gcp-serverless-compute-service
Severity: Low
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Steal Application Access Token (T1528), Unsecured Credentials (T1552)
Tactics: Initial Access (TA0001), Credential Access (TA0006)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Cloud Serverless Function Credentials Theft Analytics, Non-Human Identity Analytics

A GCP serverless compute service token was used to execute a Command Line Interface (CLI) command.

## Goal

Exfiltrate serverless token and abuse it.

## Response

Verify whether the serverless-attached identity's credentials were intentionally used in CLI. Check what CLI commands were executed using the serverless attached token. Check if the suspected serverless function is compromised.

## Variation 1: Suspicious Command Line Interface (CLI) command was executed from a GCP Cloud Build service

Name: Suspicious Command Line Interface (CLI) command was executed from a GCP Cloud Build service

## Variation 2: Suspicious Command Line Interface (CLI) command was executed from a GCP serverless compute service

Name: Suspicious Command Line Interface (CLI) command was executed from a GCP serverless compute service
Severity: Informational

## Variation 3: A Command Line Interface (CLI) command was executed from a GCP Cloud Build service

Name: A Command Line Interface (CLI) command was executed from a GCP Cloud Build service

## Variation 4: Unusual Command Line Interface (CLI) command was executed from a GCP serverless compute service

Name: Unusual Command Line Interface (CLI) command was executed from a GCP serverless compute service
Severity: Medium
