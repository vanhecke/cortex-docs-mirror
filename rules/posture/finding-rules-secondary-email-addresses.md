# Secondary Email Addresses
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002812
FType: Secondary Email Addresses is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/secondary-email-addresses

## Description

By default, all users on the account can configure a secondary email address for their profile. Setting the value to No removes the ability to configure a second email address for all users, including employees and clients. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Advanced Preferences' option from the extended left panel. Click on 'Email Settings'. Navigate to 'Secondary Email Addresses'. Select the suggested value for the 'Enable users to configure a Secondary Email Address'. Click on the 'Save' button.
