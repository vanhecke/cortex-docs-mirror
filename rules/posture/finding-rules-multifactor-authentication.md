# Multifactor authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/multifactor-authentication

## Description

By enabling this setting, users need to sign in again to start using two-factor authentication. Recommended Value: Should be equal to [ all ]

## Remediation

Remediation Instructions: From the profile page expand the 'Advanced' section of side navigation panel. Click 'Security' from the expanded section. Toggle the switch for 'Sign in with Two-Factor Authentication' to on. Click the save button at the bottom of the section.
