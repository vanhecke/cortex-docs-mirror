# SAML SSO
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: INTERCOM_ACCOUNT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/saml-sso-intercom-account-18b4b718-7828-485c-b505-2883cc7bb345

## Description

Enable your team to log in to Intercom with your Identity Provider. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' at the bottom left corner. Click on the 'Workspace' dropdown from the extended left panel. Click on 'Security'. Navigate to 'workspace' tab. Navigate to the 'Authentication methods' section. Select the suggested value for the 'SAML SSO' toggle button.
