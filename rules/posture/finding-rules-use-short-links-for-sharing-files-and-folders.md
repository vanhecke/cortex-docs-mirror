# Use short links for sharing files and folders
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001435
FType: Use short links for sharing files and folders is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/use-short-links-for-sharing-files-and-folders

## Description

Uses a shorter link format for sharing files and folders. This may be useful if you have integrations that require a shorter URL. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'Use short links for sharing files and folders.' checkbox. Click on 'Save' button.
