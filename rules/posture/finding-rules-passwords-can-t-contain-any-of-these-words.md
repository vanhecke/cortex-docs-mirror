# Passwords can't contain any of these words
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002151
FType: Passwords can't contain any of these words is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/passwords-can-t-contain-any-of-these-words

## Description

Admin can list out set of words which should not be part of passwords. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Authentication' section. Navigate to the 'Password policy' section. Input the suggested value in the 'Passwords can't contain any of these words' text box. Click on 'Save' button.
