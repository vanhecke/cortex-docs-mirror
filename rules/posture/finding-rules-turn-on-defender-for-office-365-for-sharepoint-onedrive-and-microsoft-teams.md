# Turn on Defender for Office 365 for SharePoint, OneDrive, and Microsoft Teams

ID: posture/finding-rules-turn-on-defender-for-office-365-for-sharepoint-onedrive-and-microsoft-teams
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting keeps a watch on SharePoint, OneDrive, and Microsoft Teams, and if identifies a file as malicious, the file is locked using direct integration with the file stores. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Attachments' option. On the 'Safe attachments' page, select 'Global settings'/gear icon from the command bar. On the 'Global settings' panel, select suggested value for 'Turn on Defender for Office 365 for SharePoint, OneDrive, and Microsoft Teams'. Click on 'Save'.
