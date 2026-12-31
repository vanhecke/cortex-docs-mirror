# Allow download and print for embedded files and folders
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002960
FType: Allow download and print for embedded files and folders is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-download-and-print-for-embedded-files-and-folders

## Description

This setting allows anyone on the internet to download and print embedded files and folders from websites and blogs. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Allow sharing via permalink settings and embed codes' section. Enable the 'Allow sharing via permalink settings and embed codes' toggle button. Select the suggested value for 'Allow download and print for embedded files and folders'.
