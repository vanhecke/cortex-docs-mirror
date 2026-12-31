# Password must contain Lowercase
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002852
FType: Password must contain Lowercase is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-must-contain-lowercase

## Description

The setting allows specifying the lowercase letters required for user passwords. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Settings'. Click on 'Password complexity' under the 'Administrator' section. Select the 'Company administrators are restricted to creating passwords of a specified minimum complexity' from the options. Select the 'Lowercase' checkbox. Click on the 'Submit' button.
