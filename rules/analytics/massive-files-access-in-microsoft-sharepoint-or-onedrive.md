# Massive files access in Microsoft SharePoint or OneDrive

ID: analytics/massive-files-access-in-microsoft-sharepoint-or-onedrive
Severity: Informational
Type: analytics
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: Office 365 Audit
Modules: Identity Threat Module
Tags: Data Detection & Response

A user accessed a large amount of files in Microsoft SharePoint or OneDrive. This behavior may indicate that the data is being exfiltrated.

## Goal

An attacker may access many files in a SaaS service to exfiltrate sensitive data.

## Response

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Review the files that were accessed to determine if they contain sensitive data. Verify if the user account that accessed the files is authorized to access them. Analyze the file types that were accessed. Monitor the account activity for further suspicious actions.

## Variation 1: Massive files access in Microsoft SharePoint or OneDrive from a common user-agent

Name: Massive files access in Microsoft SharePoint or OneDrive from a common user-agent

## Variation 2: Suspicious massive files access in Microsoft SharePoint or OneDrive

Name: Suspicious massive files access in Microsoft SharePoint or OneDrive
Severity: Medium

## Variation 3: Massive files access with suspicious characteristics in Microsoft SharePoint or OneDrive

Name: Massive files access with suspicious characteristics in Microsoft SharePoint or OneDrive
Severity: Low

## Variation 4: Abnormal Massive files access in Microsoft SharePoint or OneDrive

Name: Abnormal Massive files access in Microsoft SharePoint or OneDrive
Severity: Low
