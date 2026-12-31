# Protection - Identity Protection - Allow on-premises password change to reset user risk
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_ENTRAID_TENANT
FID: 160001347
FType: Protection - Identity Protection - Allow on-premises password change to reset user risk is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/protection-identity-protection-allow-on-premises-password-change-to-reset-user-risk

## Description

When this setting is enabled, changing or resetting a user's password on-premises will reset the user's risk. Please evaluate before enabling this setting. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to Entra Admin Portal (https://entra.microsoft.com/). Navigate to Protection. Navigate to Identity Protection. Navigate to settings. Check "Enable" check box under "Allow on-premises password change to reset user risk". Click on "Save".
