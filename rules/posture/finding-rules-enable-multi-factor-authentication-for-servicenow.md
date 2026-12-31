# Enable multi-factor authentication for ServiceNow
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-multi-factor-authentication-for-servicenow

## Description

Enable multi-factor authentication (MFA) for ServiceNow accounts to enhance security with additional verification steps. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.authenticate.multifactor' as true. For setting ServiceNow properties, see Add system property documentation.
