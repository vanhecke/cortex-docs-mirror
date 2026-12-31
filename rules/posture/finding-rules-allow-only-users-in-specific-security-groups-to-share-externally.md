# Allow only users in specific security groups to share externally
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001419
FType: Allow only users in specific security groups to share externally is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-only-users-in-specific-security-groups-to-share-externally

## Description

Use these settings to control sharing at the organization level in SharePoint and OneDrive. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'Allow only users in specific security groups to share externally' checkbox. Click on 'Save' button.
