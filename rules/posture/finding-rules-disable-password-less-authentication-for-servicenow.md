# Disable password-less authentication for ServiceNow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000417
FType: Password-less authentication for ServiceNow is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-password-less-authentication-for-servicenow

## Description

Prohibit password-less authentication in ServiceNow to ensure that all users authenticate with a password. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.login.no_blank_password' as true. For setting ServiceNow properties, see Add system property documentation.
