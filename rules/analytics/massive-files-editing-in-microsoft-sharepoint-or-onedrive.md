# Massive files editing in Microsoft SharePoint or OneDrive

ID: analytics/massive-files-editing-in-microsoft-sharepoint-or-onedrive
Severity: Informational
Type: analytics
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: Office 365 Audit
Modules: Identity Threat Module
Tags: Data Detection & Response

A user edited a large amount of files in Microsoft SharePoint or OneDrive. This behavior may indicate that the data of Microsoft SharePoint or OneDrive is being modified by a malicious actor.

## Goal

An attacker may edit files in a SaaS service to wipe or encrypt data in the organization.

## Response

Investigate the source account and verify if it was compromised or performed an authorized activity. Review the files that were edited to determine if they contain sensitive or critical data. Monitor the account for any further suspicious actions.

## Variation 1: Massive files editing in Microsoft SharePoint or OneDrive with suspicious parameters

Name: Massive files editing in Microsoft SharePoint or OneDrive with suspicious parameters
Severity: Low
Description: A suspicious user edited a large amount of files in Microsoft SharePoint or OneDrive. This behavior may indicate that the data of Microsoft SharePoint or OneDrive is being modified by a malicious actor.
