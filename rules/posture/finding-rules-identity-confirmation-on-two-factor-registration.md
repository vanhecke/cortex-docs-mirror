# Identity Confirmation On Two Factor Registration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000175
FType: Identity Confirmation On Two Factor Registration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-confirmation-on-two-factor-registration

## Description

Indicates whether users are required to confirm their identities when adding a verification method such as Salesforce Authenticator for multi-factor authentication (MFA), instead of requiring a re-login. (Multi-factor authentication was formerly called two-factor authentication). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Identity, and then select Identity Verification. Customize the identity verification settings and save your changes.
