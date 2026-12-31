# Choose expiration and permissions options for Anyone links
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001425
FType: Choose expiration and permissions options for Anyone links is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/choose-expiration-and-permissions-options-for-anyone-links

## Description

This setting specifies the default for your organization, but you can choose a different default link type for a site. Recommended Value: Should be equal to [ 1 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'Choose expiration and permissions options for Anyone links.' checkbox. Click on 'Save' button.
