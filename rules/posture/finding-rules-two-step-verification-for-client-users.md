# Two-step verification for client users
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002798
FType: Two-step verification for client users is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/two-step-verification-for-client-users

## Description

Two-step verification allows users to set up a phone number to receive a code via SMS or Voice. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Login & Security Policy'. Navigate to 'Two-step verification'. Select the suggested value for the 'Client users' from the checkbox. Click on the 'Save' button.
