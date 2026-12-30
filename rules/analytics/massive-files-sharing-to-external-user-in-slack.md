# Massive files sharing to external user in Slack

ID: analytics/massive-files-sharing-to-external-user-in-slack
Severity: Informational
Type: analytics
MITRE: Exfiltration Over Web Service (T1567)
Tactics: Exfiltration (TA0010)
Data sources: Slack Audit Log
Modules: Identity Threat Module
Tags: Slack

A user shared a large amount of data in Slack. This behavior may indicate that the data is being exfiltrated.

## Goal

An attacker may share files from a SaaS service to exfiltrate data from the organization.

## Response

Investigate the source account and verify if it was compromised or performed an authorized activity. Review the files that were shared to determine if they contain sensitive or critical data. Review the recipients of the share to determine if they are authorized to receive the data. Monitor the account for any further suspicious actions.

## Variation 1: Massive file sharing to external user in Slack with suspicious characteristics

Name: Massive file sharing to external user in Slack with suspicious characteristics
Severity: Low
Description: A suspicious user shared a large amount of data in Slack. This behavior may indicate that the data is being exfiltrated.
