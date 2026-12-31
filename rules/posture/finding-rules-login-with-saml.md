# Login with SAML
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCHUB_ORGANIZATION
FID: 160002622
FType: Login with SAML is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/login-with-saml

## Description

This setting allows users to log in with google. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Select your organization under 'ORGANIZATIONS' section from left panel. Click on 'Settings' from the left panel. Click on 'Security' from the left menu. Navigate to the 'Providers' for the Authentication setting. Select the suggested value against 'SAML'. Click the 'Save Changes' button.
