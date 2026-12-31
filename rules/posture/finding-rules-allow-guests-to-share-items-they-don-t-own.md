# Allow guests to share items they don't own
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001420
FType: Allow guests to share items they don't own is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-guests-to-share-items-they-don-t-own

## Description

By default, guests must have full control permission to share items externally. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'Allow guests to share items they don't own' checkbox. Click on 'Save' button.
