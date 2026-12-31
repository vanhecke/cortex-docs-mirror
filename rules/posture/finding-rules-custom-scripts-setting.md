# Custom scripts setting
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001437
FType: Custom scripts setting is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-scripts-setting

## Description

Allowing users to add scripts can give them more flexibility to customize sites, but you can't audit the scripts or block them from running after they've been added. We recommend limiting the use of custom scripts for security reasons. Recommended Value: Should be equal to [ Blocked ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Sites' menu from left menu bar. Click on 'Active Sites. Select a specific site on which the value need to be edited. Click on Edit then settings. Select suggested value for 'Custom scripts setting' checkbox. Click on 'Save' button.
