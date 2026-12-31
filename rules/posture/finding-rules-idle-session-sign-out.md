# Idle session sign-out
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_SHAREPOINT_TENANT
FID: 160001410
FType: Idle session sign-out is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-session-sign-out

## Description

Warn and then sign out users on unmanaged devices after a period of inactivity. This setting applies when users don't select to stay signed in. Recommended Value: Should be equal to [ 3600 ]

## Remediation

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Expand the 'Policies' option SharePoint admin center. Click on the 'Access control' option. Click on the 'Idle session sign-out settings. Select the suggested value for 'Idle session sign-out'. Click on the 'Save' button
