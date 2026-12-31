# Enable Custom Admin Roles for Identity Providers
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000046
FType: Custom Admin Roles for Identity Providers is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-custom-admin-roles-for-identity-providers

## Description

Create custom admin roles with granular permissions for managing Identity Providers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Admin Console, click Settings > Features. Select the recommended value for 'Enable Custom Admin Roles for Identity Providers'.
