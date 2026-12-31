# Enforce passwords for external share links
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002961
FType: Passwords for external share links is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-passwords-for-external-share-links

## Description

This setting allows users in the admin's team to set a password when creating external share links. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Enforce passwords for external share links' section. Enable the toggle button for 'Enforce passwords for external share links'.
