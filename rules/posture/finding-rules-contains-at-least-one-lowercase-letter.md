# Contains at least one lowercase letter
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002145
FType: Contains at least one lowercase letter is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/contains-at-least-one-lowercase-letter

## Description

The setting allows specifying the lowercase letters required for user passwords. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Authentication' section. Navigate to the 'Password policy' section. Select the suggested value for the 'Contain at least one lowercase letter' checkbox.
