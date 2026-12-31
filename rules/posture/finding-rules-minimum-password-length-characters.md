# Minimum Password Length (characters)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160001686
FType: Minimum Password Length is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-length-characters

## Description

Minimum number of characters required for user's password. Recommended Value: At least [ 8 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Administration' option from the left panel. Navigate to on 'Account Security Settings'. Click on the 'Password Policy' tab. Enter the suggested number into the 'Minimum Password Length' text field. Scroll down and click on the 'Update' button.
