# Allow users to upload files
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002888
FType: Allow users to upload files is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-upload-files

## Description

This setting allows to select file storages which can be used by all the users. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'File storage' section. Navigate to the 'Allow users to upload files from:' section. Select the suggested value from the options listed. Click on the 'Save changes' button.
