# SAML SSO
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/saml-sso-cisco-meraki-organization-b3de158f-adbf-43bf-bf00-d77466ecb7fb

## Description

[shared B0258]

## Remediation

Remediation Instructions: Log into the application. Choose an organization. Hover on 'Organization' from the left side panel. Click on 'Settings' under 'CONFIGURE'. Navigate to 'Authentication'. Select the 'SAML SSO enabled' from 'SAML SSO' dropdown. Click on 'Add a SAML IdP'. Enter required details. Click on the 'Save' button from the pop-up window at the bottom right corner.
