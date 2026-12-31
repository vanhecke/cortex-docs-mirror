# Disable Caching and Autocomplete on Login Page via Session settings for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000381
FType: Caching and Autocomplete on Login Page via Session settings for Salesforce is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-caching-and-autocomplete-on-login-page-via-session-settings-for-salesforce

## Description

Disable caching and autocomplete on the Salesforce login page to prevent unauthorized access and data leakage. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Uncheck Enable caching and autocomplete on login page.
