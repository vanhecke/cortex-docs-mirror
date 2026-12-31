# Minimum special characters in the password for external shared links
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002963
FType: Minimum special characters in the password for external shared links is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-special-characters-in-the-password-for-external-shared-links

## Description

The setting is used to specify the number of special characters required for passwords. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Enforce passwords for external share links' section. Enable the toggle button for 'Enforce passwords for external share links'. Select the checkbox against 'Minimum special characters'. Select the suggested value from the dropdown list.
