# Enhance password requirements for Docusign
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000359
FType: Enhance password requirements for Docusign is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enhance-password-requirements-for-docusign

## Description

Strengthen password requirements for Docusign accounts to ensure robust password security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In DocuSign dashboard - Go to Account > Security setting in the side panel. Set "Login Requirements" - Minimum password length of 9 characters. Password must include at least: At least one uppercase character. At least one lowercase character. At least one digit. At least one special character (!, @, #...). Have a minimum password age of 8 days.
