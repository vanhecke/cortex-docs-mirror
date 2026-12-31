# Disable Administrators Can Log In As Any User for Salesforce
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000380
FType: Administrators Can Log In As Any User for Salesforce is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-administrators-can-log-in-as-any-user-for-salesforce

## Description

Prevent administrators from logging in as any user in Salesforce to enhance security and protect user privacy. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, enter Login Access Policies in the Quick Find box, then select Login Access Policies. Deselect Administrators Can Log in as Any User.
