# Enable custom admin roles for device permissions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000043
FType: Custom admin roles for device permissions is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-custom-admin-roles-for-device-permissions

## Description

Create custom admin roles with granular permissions for managing devices. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Admin Console, click Settings > Features. Select the recommended value for 'Enable custom admin roles for device permissions'.
