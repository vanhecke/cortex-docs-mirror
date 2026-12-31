# Multi-factor Authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/multi-factor-authentication-zoho-one-organization-283cee95-9fe7-4950-9831-4e1036d9bcdb

## Description

This setting enforces 2FA for all members of the Organization during login. This will add an extra layer of security to the user's account. Zoho has provided various MFA option. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Multi-factor Authentication' tab. Click on the 'Setup' button. Manage the MFA as per the suggested value.
