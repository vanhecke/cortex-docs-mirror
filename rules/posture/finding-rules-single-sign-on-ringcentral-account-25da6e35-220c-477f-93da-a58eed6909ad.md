# Single Sign-on
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: RINGCENTRAL_ACCOUNT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-ringcentral-account-25da6e35-220c-477f-93da-a58eed6909ad

## Description

This setting allows enforcement of SSO so that all organization members must authenticate via an IDP. Recommended Value: Should be equal to [ Enforce SSO login only ]

## Remediation

Remediation Instructions: Log into the application. Click on 'More' in the menu bar. Click on 'Security and Compliance'. Click 'Single Sign-on' under 'Security and Compliance'. Enable the 'Enable SSO Service' checkbox. Select the suggested value for 'Manage Your Login' from dropdown. Click on 'Save' button.
