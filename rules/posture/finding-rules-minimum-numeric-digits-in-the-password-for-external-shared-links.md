# Minimum numeric digits in the password for external shared links
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002964
FType: Minimum numeric digits in the password for external shared links is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-numeric-digits-in-the-password-for-external-shared-links

## Description

This setting is used to set minimum number of numeric characters required in the password for the link. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Enforce passwords for external share links' section. Enable the toggle button for 'Enforce passwords for external share links'. Select the checkbox against 'Minimum numeric digits'. Select the suggested value from the dropdown list.
