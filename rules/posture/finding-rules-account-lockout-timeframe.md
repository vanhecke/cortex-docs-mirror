# Account Lockout Timeframe
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: QUALTRICS_ORGANIZATION
FID: 160001692
FType: Account Lockout Timeframe is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/account-lockout-timeframe

## Description

An account would be locked after a number of consecutive failed login attempts are made within a specific time frame by the user. Recommended Value: At most [ 60 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Security' tab. Select the suggested value from drop-down under 'Account Lockout' section. Click on the 'Save Security Settings' button.
