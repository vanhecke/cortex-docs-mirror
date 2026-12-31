# Massive file downloads from SaaS service
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: Box Audit Log; DropBox; Google Workspace Audit Logs; Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-file-downloads-from-saas-service

## Description

A user downloaded a large volume of files from an organizational SaaS service, either exceeding the normal file count or size for the user's typical behavior.

## Attacker's goals

An attacker may download files from a SaaS service to exfiltrate sensitive data.

## Investigative actions

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Review the files that were downloaded to determine if they contain sensitive data. Verify if the user account that downloaded the files is authorized to access them. Analyze the file types that were downloaded. Monitor the account for any further suspicious actions.

## Variations (fields that differ from the rule above)

### Suspicious SaaS service file downloads
Sev: Low

**Description:**
A user downloaded a large volume of files from an organizational SaaS service, either exceeding the normal file count or size for the user's typical behavior. The user connected from an unknown IP and displayed suspicious characteristics.

### Massive file downloads from SaaS service via an anonymizing IP
Sev: Low

**Description:**
A user downloaded a large volume of files from an organizational SaaS service, either exceeding the normal file count or size for the user's typical behavior. The files were downloaded from an IP address marked as an anonymous tunnel or a TOR proxy.

### Massive file downloads from SaaS service by terminated user
Sev: Low

### Massive code file downloads from SaaS service
Sev: Low
