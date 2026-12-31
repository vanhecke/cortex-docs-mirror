# Single sign-on
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: AHA_INSTANCE
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-aha-instance-d3e4261a-e61c-40e8-b63e-b9f2ad6723ca

## Description

This setting allows enforcement of SSO so that all organization members must authenticate via an identity provider(IDP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' in the top right corner. Click on the 'Account' Setting under the gear icon. Navigate to the 'Account' section. Click on 'Security and Single sign-on' from the left panel. Navigate to 'Single sign-on'. Click on the suggested value of the 'SAML 2.0 configuration Configuration' button.
