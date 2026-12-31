# Turn on Defender for Office 365 for SharePoint, OneDrive, and Microsoft Teams
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001380
FType: Defender for Office 365 for SharePoint, OneDrive, and Microsoft Teams is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-defender-for-office-365-for-sharepoint-onedrive-and-microsoft-teams

## Description

This setting keeps a watch on SharePoint, OneDrive, and Microsoft Teams, and if identifies a file as malicious, the file is locked using direct integration with the file stores. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Attachments' option. On the 'Safe attachments' page, select 'Global settings'/gear icon from the command bar. On the 'Global settings' panel, select suggested value for 'Turn on Defender for Office 365 for SharePoint, OneDrive, and Microsoft Teams'. Click on 'Save'.
