# Massive files download in Slack

ID: analytics/massive-files-download-in-slack
Severity: Informational
Type: analytics
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: Slack Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response, Slack

A user downloaded a large amount of data in Slack. This behavior may indicate that the data is being exfiltrated.

## Goal

An attacker may download files from a SaaS service to exfiltrate sensitive data.

## Response

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Review the files that were downloaded to determine if they contain sensitive data. Verify if the user account that downloaded the files is authorized to access them. Analyze the file types that were downloaded. Monitor the account for any further suspicious actions.

## Variation 1: Massive files download in Slack with suspicious characteristics

Name: Massive files download in Slack with suspicious characteristics
Severity: Low
Description: A suspicious user downloaded a large amount of data in Slack. This behavior may indicate that the data is being exfiltrated.
