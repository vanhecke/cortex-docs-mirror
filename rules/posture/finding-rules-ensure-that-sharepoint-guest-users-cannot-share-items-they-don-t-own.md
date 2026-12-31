# Ensure that SharePoint guest users cannot share items they don't own
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000631
FType: SharePoint guest users cannot share items they don't own is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-sharepoint-guest-users-cannot-share-items-they-don-t-own

## Description

Ensure that SharePoint guest users cannot share items they don't own to prevent unauthorized sharing and maintain control over shared content. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set SharePoint sharing settings, use the Microsoft 365 Admin Center: Under Admin centers select SharePoint. Expand Policies then select Sharing. Expand More external sharing settings, uncheck Allow guests to share items they don't own. Click Save.
