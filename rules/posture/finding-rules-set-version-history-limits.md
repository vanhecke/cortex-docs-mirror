# Set version history limits

ID: posture/finding-rules-set-version-history-limits
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Version history limits control how versions are stored in a SharePoint document library or OneDrive account. Limits can be set at organization, site, library or OneDrive user account level allowing admins and site owners the ability to better manage content recovery and auditing requirements. Global and SharePoint admins in Microsoft 365 can set version history limits at the organization level. Recommended Value: Should be equal to [ 30 ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Settings' menu from left menu bar. Click on 'Version History Limits. Select suggested value for 'Set Vetsion History Limits' checkbox. Click on 'Save' button.
