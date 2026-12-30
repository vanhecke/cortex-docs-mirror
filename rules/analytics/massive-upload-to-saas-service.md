# Massive upload to SaaS service

ID: analytics/massive-upload-to-saas-service
Severity: Informational
Type: analytics
MITRE: Exfiltration Over Web Service (T1567), Exfiltration Over Web Service: Exfiltration to Cloud Storage (T1567.002), Data Staged: Remote Data Staging (T1074.002)
Tactics: Exfiltration (TA0010), Collection (TA0009)
Data sources: Box Audit Log, DropBox, Google Workspace Audit Logs, Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response

A user uploaded a large amount of data to an organizational cloud storage. This behavior may indicate that the data is being exfiltrated or staged.

## Goal

An attacker may upload files to a SaaS service to stage and exfiltrate data from the organization.

## Response

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Review the files that were uploaded to determine if they contain sensitive data. Verify if the user account that uploaded the files is authorized to access them. Analyze the file types that were uploaded. Monitor the account for any further suspicious actions.

## Variation 1: Massive upload to SaaS service by suspicious user

Name: Massive upload to SaaS service by suspicious user
Severity: Low
Description: A suspicious user uploaded a large amount of data to an organizational cloud storage. This behavior may indicate that the data is being exfiltrated or staged.
