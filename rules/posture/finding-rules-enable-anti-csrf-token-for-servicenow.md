# Enable anti-CSRF token for ServiceNow
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000428
FType: Anti-CSRF token for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-anti-csrf-token-for-servicenow

## Description

Implement an anti-CSRF token in ServiceNow to protect against cross-site request forgery attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.security.use_csrf_token' as true. For setting ServiceNow properties, see Add system property documentation.
