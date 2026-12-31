# Allow external sharing in My Folders
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002959
FType: Allow external sharing in My Folders is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-external-sharing-in-my-folders

## Description

This setting allows users to share files and folders externally from My Folders. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Allow files and folders to be shared outside this team' section. Enable the 'Allow files and folders to be shared outside this team' toggle button. Navigate to the 'Allow external sharing in My Folders' section. Select the suggested value for 'Allow external sharing in My Folders'.
