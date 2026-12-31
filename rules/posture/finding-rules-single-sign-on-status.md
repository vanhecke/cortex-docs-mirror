# Single Sign-On Status
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-status

## Description

This setting allows enforcement of SAML SSO so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ Enabled ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Settings'. Click on 'Custom domain and single sign-on' from the Manage Settings Account configuration. Select the suggested value from the options under 'Single Sign-On Status'. Enter all the required data. Click on the 'Save changes' button.
