# Obscure secret answer for password resets for Salesforce
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000404
FType: Obscure secret answer for password resets for Salesforce is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/obscure-secret-answer-for-password-resets-for-salesforce

## Description

Hide the secret answer during password resets in Salesforce to protect against unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, enter Password Policies in the Quick Find box, then select Password Policies. Select Obscure secret answer for password resets.
