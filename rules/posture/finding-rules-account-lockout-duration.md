# Account Lockout Duration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: QUALTRICS_ORGANIZATION
FID: 160001693
FType: Account Lockout Duration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/account-lockout-duration

## Description

This setting sets the period for how long (in minute) the account is locked for the users. Recommended Value: At most [ 60 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Security' tab. Select the suggested value from drop-down of 'Number of minutes the account is locked'. Click on the 'Save Security Settings' button.
