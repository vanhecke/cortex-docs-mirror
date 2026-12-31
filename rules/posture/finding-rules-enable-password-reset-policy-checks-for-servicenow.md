# Enable Password Reset Policy Checks for ServiceNow
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000414
FType: Password Reset Policy Checks for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-password-reset-policy-checks-for-servicenow

## Description

Implement policy checks for password resets in ServiceNow to ensure compliance with security standards. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.enable.password_policy' as true. For setting ServiceNow properties, see Add system property documentation.
