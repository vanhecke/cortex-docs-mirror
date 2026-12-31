# Apps that don't use modern authentication
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001411
FType: Apps that don't use modern authentication is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/apps-that-don-t-use-modern-authentication

## Description

Some third-party apps and previous versions of Office can't enforce device-based restrictions. Use this setting to block all access from these apps. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Expand the 'Policies' option SharePoint admin center. Click on the 'Access control' option. Click on the 'Site-level access restriction'. Select the suggested value for 'Apps that don't use modern authentication'. Click on the 'Save' button
