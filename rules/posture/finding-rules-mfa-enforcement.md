# MFA enforcement
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: REDIS_LABS_ACCOUNT
FID: 160002777
FType: MFA enforcement is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mfa-enforcement

## Description

This setting enforces MFA for all members of the Organization during login to redis labs cloud. This will add an extra layer of security to the user's account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Account Settings' from the side left panel. Navigate to the 'Security' section. Select the suggested value for the 'MFA enforcement' toggle button.
