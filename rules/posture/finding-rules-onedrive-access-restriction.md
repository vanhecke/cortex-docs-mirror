# OneDrive access restriction
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001430
FType: OneDrive access restriction is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/onedrive-access-restriction

## Description

Use this setting to allow only users in specific security groups to access OneDrive content. You can add up to 10 security groups. Users not in these security groups will lose access to all OneDrive content. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Expand the 'Policies' option SharePoint admin center. Click on the 'Access control' option. Click on the 'Onedrive access restriction'. Select the suggested value for 'Onedrive access restriction'. Click on the 'Save' button.
