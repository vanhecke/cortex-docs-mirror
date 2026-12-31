# Password must contain special characters
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002079
FType: Password must contain special characters is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-must-contain-special-characters

## Description

Require user's password to contain a special character. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Password Policy' tab. Enable the 'Special characters (#, $, %, &, etc...)' checkbox under the 'Password must contain' section. Click on the 'Update' button.
