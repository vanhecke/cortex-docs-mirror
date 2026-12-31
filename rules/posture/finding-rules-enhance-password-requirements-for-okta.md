# Enhance password requirements for Okta
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000375
FType: Enhance password requirements for Okta is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enhance-password-requirements-for-okta

## Description

Strengthen password requirements for Okta accounts to ensure higher security standards. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In Okta's dashboard - Go to Security > Authentication panel. Under the "Password" tab. Select "Edit" the policy and check the additional complexity requirement options. Lower case, letter Upper case, letter Number (0-9), Symbol (e.g., !@#$%^&*), Does not contain part of username, Does not contain first name and Does not contain last name. Minimum length" should be equal or above 8 characters.
