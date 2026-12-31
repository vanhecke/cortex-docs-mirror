# Choose the type of link that's selected by default when users share files and folders in SharePoint and OneDrive
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001423
FType: Choose the type of link that's selected by default when users share files and folders in SharePoint and OneDrive is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/choose-the-type-of-link-that-s-selected-by-default-when-users-share-files-and-folders-in

## Description

This setting specifies the default for your organization, but you can choose a different default link type for a site. Recommended Value: Should be equal to [ 1 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'Choose the type of link that's selected by default when users share files and folders in SharePoint and OneDrive.' checkbox. Click on 'Save' button.
