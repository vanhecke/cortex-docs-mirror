# Massive upload to SaaS service
Sev: Informational
Tactic: Exfiltration (TA0010); Collection (TA0009)
Tech: Exfiltration Over Web Service (T1567); Exfiltration Over Web Service: Exfiltration to Cloud Storage (T1567.002); Data Staged: Remote Data Staging (T1074.002)
ReqData: Box Audit Log; DropBox; Google Workspace Audit Logs; Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-upload-to-saas-service

## Description

A user uploaded a large amount of data to an organizational cloud storage. This behavior may indicate that the data is being exfiltrated or staged.

## Attacker's goals

An attacker may upload files to a SaaS service to stage and exfiltrate data from the organization.

## Investigative actions

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Review the files that were uploaded to determine if they contain sensitive data. Verify if the user account that uploaded the files is authorized to access them. Analyze the file types that were uploaded. Monitor the account for any further suspicious actions.

## Variations (fields that differ from the rule above)

### Massive upload to SaaS service by suspicious user
Sev: Low

**Description:**
A suspicious user uploaded a large amount of data to an organizational cloud storage. This behavior may indicate that the data is being exfiltrated or staged.
