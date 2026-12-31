# Password expire after day(s)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002794
FType: Password expire after day(s) is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expire-after-day-s

## Description

Enforces the user to change the password once the days in the expiration timer expire. Expiration is set in Days. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Password Requirements'. Enter the suggested value in the 'The password expires after' textbox. Click on the 'Save' button.
