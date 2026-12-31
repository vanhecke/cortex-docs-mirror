# Choose whether SSO is optional or required
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CONVO_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/choose-whether-sso-is-optional-or-required

## Description

Using this setting, SSO can be made optional or required. Recommended Value: Should be equal to [ Required ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile' at the top right corner. Click on the 'Settings' option. Click on 'Single sign on' from the left side panel. Navigate to the 'Single Sign-On (SSO) Authentication via the SAML0' section. Select the suggested value for the 'Enable SSO' radio button. Select the 'Required' Option 'Choose whether SSO is optional or required'. Click on the 'Save Changes' button.
