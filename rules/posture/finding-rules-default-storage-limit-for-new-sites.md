# Default storage limit for new sites
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001416
FType: Default storage limit for new sites is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/default-storage-limit-for-new-sites

## Description

The amount of SharePoint space your organization has is based on the number of licenses (see SharePoint Limits) you have. If you're a Global Administrator in Microsoft 365, you can Add storage space for your subscription if you run out of storage space. Recommended Value: Should be equal to [ 102400 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Settings' menu from left menu bar. Click on 'Site creation'. Select suggested value for 'Default storage limit for new sites' checkbox. Click on 'Save' button.
