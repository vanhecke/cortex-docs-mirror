# Encrypted Email
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002811
FType: Encrypted Email is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/encrypted-email

## Description

This option is used to enable the encrypted email feature. Setting the option to No prevents users from sending or responding to encrypted email messages. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Advanced Preferences' option from the extended left panel. Click on 'Email Settings'. Navigate to 'Encrypted Email'. Select the suggested value for the 'Enable Encrypted Email'. Click on the 'Save' button.
