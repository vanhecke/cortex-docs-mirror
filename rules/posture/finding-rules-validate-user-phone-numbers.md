# Validate User Phone Numbers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002260
FType: Validate User Phone Numbers is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/validate-user-phone-numbers

## Description

Enforces E.164 standard for phone numbers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in as admin. Go to Admin Center → People → Configuration → Settings. Enable validation. Save changes.
