# Identity Confirmation On Email Change
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000174
FType: Identity Confirmation On Email Change is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/identity-confirmation-on-email-change

## Description

Indicates whether a user’s identity is confirmed when changing their email address, instead of requiring a re-login. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Identity, and then select Identity Verification. Customize the identity verification settings and save your changes.
