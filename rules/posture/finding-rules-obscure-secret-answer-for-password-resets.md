# Obscure secret answer for password resets
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000121
FType: Obscure secret answer for password resets is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/obscure-secret-answer-for-password-resets

## Description

Hide answers to security questions as the user types. The default is to show the answer in plain text. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Password Policies' in the quick find box and go to it. Set the suggested value for the 'Obscure secret answer for password resets' check box. Click 'save' at the bottom of the table.
