# Manage the default super admin role assignment for public client apps
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000053
FType: Manage the default super admin role assignment for public client apps is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manage-the-default-super-admin-role-assignment-for-public-client-apps

## Description

Automatically assign the super admin role to all newly created public client apps. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to the Okta Admin Console using your Admin Account. Navigate to Settings > Account. In the public client app, admins manage the default super admin role assignment for public client apps. Do not uncheck Automatically assign the Super Admin role to all newly created public client applications. Click save.
