# Require HttpOnly attribute for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000407
FType: HttpOnly attribute for Salesforce is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-httponly-attribute-for-salesforce

## Description

Enable the HttpOnly attribute for Salesforce cookies to protect against cross-site scripting (XSS) attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Select Require HttpOnly attribute.
