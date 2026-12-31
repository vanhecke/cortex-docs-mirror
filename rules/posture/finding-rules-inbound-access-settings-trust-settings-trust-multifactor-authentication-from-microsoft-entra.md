# Inbound access settings - Trust settings - Trust multifactor authentication from Microsoft Entra tenants
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001344
FType: Inbound access settings - Trust settings - Trust multifactor authentication from Microsoft Entra tenants is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/inbound-access-settings-trust-settings-trust-multifactor-authentication-from-microsoft-entra

## Description

Configure whether your Conditional Access policies will accept claims from other Microsoft Entra tenants when external users access your resources. The default settings apply to all external Microsoft Entra tenants except those with organization-specific settings. Select this checkbox to allow your Conditional Access policies to trust MFA claims from external organizations. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit inbound defaults" under Inbound access settings. Navigate to B2B direct connect -> Trust settings. Uncheck "Trust multifactor authentication from Microsoft Entra tenants". Click on "Save".
