# Outbound access settings - B2B collaboration- Users and groups - Access status
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001328
FType: Outbound access settings - B2B collaboration- Users and groups - Access status is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/outbound-access-settings-b2b-collaboration-users-and-groups-access-status

## Description

B2B collaboration outbound access settings determine whether your users can be invited to external Microsoft Entra tenants for B2B collaboration and added to their directories as guests. These default settings apply to all external Microsoft Entra tenants except those with organization-specific settings. Below, specify whether your users and groups can be invited for B2B collaboration and the external applications they can access. Recommended Value: Should be equal to [ blocked ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit outbound defaults" under Outbound access settings. Navigate to B2B collaboration -> Users and groups. Select "Block access" under Access status. Click on "Save".
