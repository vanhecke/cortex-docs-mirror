# Enable Content Security Policy protection for email templates for Salesforce
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000387
FType: Content Security Policy protection for email templates for Salesforce is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-content-security-policy-protection-for-email-templates-for-salesforce

## Description

Enforce content security policy on Salesforce email templates to mitigate security risks like XSS attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, then select Session Settings. Select Enable Stricter Content Security Policy.
