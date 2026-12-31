# External sharing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001438
FType: External sharing is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/external-sharing

## Description

The sharing settings available for this site depend on your organization-level settings. Recommended Value: Should be equal to [ Only people in your organization ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Sites' menu from left menu bar. Click on 'Active Sites. Select a specific site on which the value need to be edited. Click on sharing. Select suggested value for 'External sharing' checkbox. Click on 'Save' button.
