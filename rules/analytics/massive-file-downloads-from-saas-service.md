# Massive file downloads from SaaS service

ID: analytics/massive-file-downloads-from-saas-service
Severity: Informational
Type: analytics
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: Box Audit Log, DropBox, Google Workspace Audit Logs, Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Data Detection & Response

A user downloaded a large volume of files from an organizational SaaS service, either exceeding the normal file count or size for the user's typical behavior.

## Goal

An attacker may download files from a SaaS service to exfiltrate sensitive data.

## Response

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Review the files that were downloaded to determine if they contain sensitive data. Verify if the user account that downloaded the files is authorized to access them. Analyze the file types that were downloaded. Monitor the account for any further suspicious actions.

## Variation 1: Suspicious SaaS service file downloads

Name: Suspicious SaaS service file downloads
Severity: Low
Description: A user downloaded a large volume of files from an organizational SaaS service, either exceeding the normal file count or size for the user's typical behavior. The user connected from an unknown IP and displayed suspicious characteristics.

## Variation 2: Massive file downloads from SaaS service via an anonymizing IP

Name: Massive file downloads from SaaS service via an anonymizing IP
Severity: Low
Description: A user downloaded a large volume of files from an organizational SaaS service, either exceeding the normal file count or size for the user's typical behavior. The files were downloaded from an IP address marked as an anonymous tunnel or a TOR proxy.

## Variation 3: Massive file downloads from SaaS service by terminated user

Name: Massive file downloads from SaaS service by terminated user
Severity: Low

## Variation 4: Massive code file downloads from SaaS service

Name: Massive code file downloads from SaaS service
Severity: Low
