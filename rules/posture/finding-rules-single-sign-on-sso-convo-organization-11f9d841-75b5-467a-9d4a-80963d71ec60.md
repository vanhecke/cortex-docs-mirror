# Single Sign-On (SSO)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CONVO_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-sso-convo-organization-11f9d841-75b5-467a-9d4a-80963d71ec60

## Description

This setting allows enforcement of SSO so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' at the top right corner. Click on the 'Settings' option. Click on 'Single sign on' from the left side panel. Navigate to the 'Single Sign-On (SSO) Authentication via the SAML0' section. Select the suggested value for the 'Enable SSO' radio button. Click on the 'Save Changes' button.
