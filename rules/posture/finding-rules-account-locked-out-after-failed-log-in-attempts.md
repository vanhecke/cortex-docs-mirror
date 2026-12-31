# Account locked out after failed log in attempts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002799
FType: Account locked out after failed log in attempts is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/account-locked-out-after-failed-log-in-attempts

## Description

This setting lets them select the number of times they can enter an invalid password before being locked out of the account for a specific period. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Login & Security Policy'. Select the suggested value from the 'Account lock-out configuration' for the 'Users are locked out after failed log in attempts' dropdown. Click on the 'Save' button.
