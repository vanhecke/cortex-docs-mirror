# Require Multi-Factor Authentication (MFA)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONGODB_ATLAS_ORGANIZATION
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-multi-factor-authentication-mfa

## Description

This setting enforces MFA for all members of the Organization during login. This will add an extra layer of security to the user's account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select an organization by clicking the dropdown menu in the upper left corner. Click on the 'Organization Settings' option from the bottom of the left side panel. Toggle the 'Require Multi-Factor Authentication' to the suggested value.
