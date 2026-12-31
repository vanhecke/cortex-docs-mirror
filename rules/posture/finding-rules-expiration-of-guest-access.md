# Expiration of guest access
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001440
FType: Expiration of guest access is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/expiration-of-guest-access

## Description

If you want to change the guest access expiration setting for this site, clear the Same as organization-level setting check boxes and set the values that you want to use for this site. Recommended Value: Should be equal to [ 30 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Sites' menu from left menu bar. Click on 'Active Sites. Select a specific site on which the value need to be edited. Click on sharing. Select suggested value for 'Expiration of guest access' checkbox. Click on 'Save' button.
