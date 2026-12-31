# Ask Users to Register
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002257
FType: Ask Users to Register is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ask-users-to-register

## Description

Requires user email verification before tickets appear. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in as admin. Go to Admin Center → People → Configuration → Settings. Enable 'Ask users to register'. Save changes.
