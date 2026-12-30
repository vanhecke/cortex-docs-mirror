# External SaaS file-sharing activity

ID: analytics/external-saas-file-sharing-activity
Severity: Informational
Type: analytics
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: Box Audit Log, DropBox, Google Workspace Audit Logs, Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response

A user shared files from within a SaaS service to an external domain.

## Goal

An attacker may share files from a SaaS service to exfiltrate sensitive data.

## Response

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Determine if the files are shared with users outside the organization and if the recipients are familiar. Review the files that were shared to determine if they contain sensitive data. Analyze the file types that were shared. Monitor the account for any further suspicious actions.

## Variation 1: SaaS external file sharing to an abnormal domain

Name: SaaS external file sharing to an abnormal domain
Severity: Low
Description: A user shared files to an external domain, which the organization does not typically share files with.
