# Outbound access settings - B2B Direct connect - External Applications - Access status
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001332
FType: Outbound access settings - B2B Direct connect - External Applications - Access status is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/outbound-access-settings-b2b-direct-connect-external-applications-access-status

## Description

Outbound access settings determine how your users and groups can interact with apps and resources in external organizations. The default settings apply to all your cross-tenant scenarios unless you configure organizational settings to override them for a specific organization. Recommended Value: Should be equal to [ blocked ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit outbound defaults" under Outbound access settings. Navigate to B2B direct connect -> External applications. Select "Block access" under Access status. Click on "Save".
