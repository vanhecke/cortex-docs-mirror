# Enable Security Emails
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002239
FType: Security Emails is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-security-emails

## Description

enabling this setting sends security-related emails like Password reset,Trusted devices,X.509 and PGP certificate expiration notifications. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select the suggested value for the 'Enable Security Emails' checkbox. Select an option from the list under 'Enable Security Emails'. Click on the 'OK' button at the bottom.
