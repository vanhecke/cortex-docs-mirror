# Inbound access settings - Trust settings - Trust compliant devices
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001345
FType: Inbound access settings - Trust settings - Trust compliant devices is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/inbound-access-settings-trust-settings-trust-compliant-devices

## Description

Configure whether your Conditional Access policies will accept claims from other Microsoft Entra tenants when external users access your resources. The default settings apply to all external Microsoft Entra tenants except those with organization-specific settings. Allows your Conditional Access policies to trust compliant device claims from an external organization when their users access your resources. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Identity->External Identities ->Cross-tenant access settings from left panel. Navigate to Default settings. Click on "Edit inbound defaults" under Inbound access settings. Navigate to B2B direct connect -> Trust settings. Uncheck "Trust compliant devices". Click on "Save".
