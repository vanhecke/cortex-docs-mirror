# Site-level access restriction
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001429
FType: Site-level access restriction is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/site-level-access-restriction

## Description

This setting lets you and other Global or SharePoint Administrators restrict access to sites across your organization. You can restrict the site access to security groups and Microsoft 365 groups. This applies to group-connected, Teams-connected, and non-group connected sites, giving you control over who can access the site's content. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Expand the 'Policies' option SharePoint admin center. Click on the 'Access control' option. Click on the 'Site-level access restriction'. Select the suggested value for 'Site-level access restriction'. Click on the 'Save' button.
