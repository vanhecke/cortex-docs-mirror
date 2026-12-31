# Choose the permission that's selected by default for sharing links
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001424
FType: Choose the permission that's selected by default for sharing links is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/choose-the-permission-that-s-selected-by-default-for-sharing-links

## Description

This setting specifies the default for your organization, but you can choose a different default link type for a site. Recommended Value: Should be equal to [ 1 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'Choose the permission that's selected by default for sharing links.' checkbox. Click on 'Save' button.
