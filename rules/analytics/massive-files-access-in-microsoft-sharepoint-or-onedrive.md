# Massive files access in Microsoft SharePoint or OneDrive
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: Office 365 Audit
DetMods: Identity Threat Module
Tags: Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-files-access-in-microsoft-sharepoint-or-onedrive

## Description

A user accessed a large amount of files in Microsoft SharePoint or OneDrive. This behavior may indicate that the data is being exfiltrated.

## Attacker's goals

An attacker may access many files in a SaaS service to exfiltrate sensitive data.

## Investigative actions

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Review the files that were accessed to determine if they contain sensitive data. Verify if the user account that accessed the files is authorized to access them. Analyze the file types that were accessed. Monitor the account activity for further suspicious actions.

## Variations (fields that differ from the rule above)

### Massive files access in Microsoft SharePoint or OneDrive from a common user-agent

### Suspicious massive files access in Microsoft SharePoint or OneDrive
Sev: Medium

### Massive files access with suspicious characteristics in Microsoft SharePoint or OneDrive
Sev: Low

### Abnormal Massive files access in Microsoft SharePoint or OneDrive
Sev: Low
