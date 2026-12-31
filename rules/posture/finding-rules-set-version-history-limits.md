# Set version history limits
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001431
FType: Version history limits is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-version-history-limits

## Description

Version history limits control how versions are stored in a SharePoint document library or OneDrive account. Limits can be set at organization, site, library or OneDrive user account level allowing admins and site owners the ability to better manage content recovery and auditing requirements. Global and SharePoint admins in Microsoft 365 can set version history limits at the organization level. Recommended Value: Should be equal to [ 30 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Settings' menu from left menu bar. Click on 'Version History Limits. Select suggested value for 'Set Vetsion History Limits' checkbox. Click on 'Save' button.
