# Two-factor authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: LOKALISE_ORGANIZATION
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/two-factor-authentication-lokalise-organization-fbf929f9-24b2-4efb-b01d-489e3cab9977

## Description

This setting enforces 2FA for all members of the organization during login. It adds an extra layer of security to the user's account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' at the bottom left panel. Select the team. Click on the 'Team settings'. Click on 'Advanced Security' from the extended left panel. Navigate to the 'Two-factor authentication' section. Select the suggested value for the 'Enforce two-factor authentication' checkbox. Click on the 'Save' button.
