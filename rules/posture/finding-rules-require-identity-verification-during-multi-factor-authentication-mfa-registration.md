# Require identity verification during multi-factor authentication (MFA) registration
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000126
FType: Identity verification during multi-factor authentication (MFA) registration is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-identity-verification-during-multi-factor-authentication-mfa-registration

## Description

Requires users to confirm their identities to add a two-factor authentication method, such as Salesforce Authenticator, instead of requiring a relogin as before. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Multi-Factor Authentication' section set the suggested value for the 'Require identity verification during multi-factor authentication (MFA) registration' check box. Click 'save' at the bottom of the page.
