# Account locked out Duration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002800
FType: Account locked out Duration is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/account-locked-out-duration

## Description

This setting lets the user select the number of times a user can enter an invalid password before being locked out of the account for a specific period. Recommended Value: At least [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Login & Security Policy'. Select the suggested value from the 'Account lock-out configuration' for the 'Users are locked for minutes if they trigger a lockout' dropdown. Click on the 'Save' button.
