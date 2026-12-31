# Disable Inactive Accounts
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: QUALTRICS_ORGANIZATION
FID: 160001694
FType: Inactive Accounts is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-inactive-accounts

## Description

This setting disables the accounts which are not active for a period of days. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Security' tab. Select the suggested value from drop-down under 'Disable Inactive Accounts'. Click on the 'Save Security Settings' button.
