# FTPS Access
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002814
FType: FTPS Access is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ftps-access

## Description

This setting uses FTP with SSL/TLS encryption for an extra layer of security. If FTPS is enabled but regular FTP Access is disabled, the user can ensure that transfers over FTP will always be encrypted. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Advanced Preferences' option from the extended left panel. Click on 'Enable ShareFile Tools'. Navigate to 'External Tools'. Select the suggested value for the 'FTPS Access' checkbox. Click on the 'Submit Changes' button.
