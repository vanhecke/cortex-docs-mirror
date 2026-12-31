# Minimum password length for external shared links
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002962
FType: Minimum password length for external shared links is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-length-for-external-shared-links

## Description

This setting is is used to set the minimum password length. Recommended Value: At least [ 9 ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Enforce passwords for external share links' section. Enable the toggle button for 'Enforce passwords for external share links'. Select the checkbox against 'Minimum password length'. Select the suggested value from the dropdown list.
