# Number of Account Admins
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: HARNESS_ACCOUNT
FID: 160001231
FType: Number of Account Admins is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-account-admins-harness-account-bd6fb7ef-1c1e-4a1b-8137-a368bb757cd3

## Description

This setting lets the user view/manage the account admins in the application. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear' icon of the 'ACCOUNT SETTING' from the bottom left menu bar. Click on the 'Organizations' from the extended left panel. Select 'organization'. Navigate to the 'Organization Level Access Control and Audit Trail' section. Click on the 'Access Control' card. Manage roles as per the suggested value.
