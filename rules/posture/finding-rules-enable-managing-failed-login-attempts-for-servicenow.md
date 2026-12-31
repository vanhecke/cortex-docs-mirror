# Enable managing failed login attempts for ServiceNow
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000423
FType: Managing failed login attempts for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-managing-failed-login-attempts-for-servicenow

## Description

Implement management of failed login attempts in ServiceNow to prevent brute force attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to System Policy > Script Actions. Search for the name *SNC User. To enable management of failed login attempts, change the Active state of either the SNC User Lockout Check with Auto Unlock or SNC User Lockout Check scripts actions from false to true. To reset the failed login counter after a successful login, you can activate the SNC User Clear script action.
