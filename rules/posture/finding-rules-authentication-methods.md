# Authentication methods
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001317
FType: Authentication methods is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authentication-methods

## Description

Use this policy to configure the authentication methods your users may register and use. If a user is in scope for a method, they may use it to authenticate and for password reset. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'Security' from left menu. Click on 'Authentication methods' from left menu. Enable atleast one authentication method with target set to 'All users'. Click on save button.
