# Cannot be the same as their last password(s)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002795
FType: Cannot be the same as their last password(s) is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/cannot-be-the-same-as-their-last-password-s

## Description

Restricts users from reusing the last used password. i.e. Restrict the number of re-used passwords. Recommended Value: At least [ 3 ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Password Requirements'. Enter the suggested value in the 'Cannot be the same as their last' textbox. Click on the 'Save' button.
