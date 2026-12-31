# External user can remove files
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002915
FType: External user can remove files is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/external-user-can-remove-files

## Description

This setting allows external user to remove any file from shared tasks, projects, and folders. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on the 'User Types' from the left panel. Click on the 'Full licenses' tab. Click on 'Collaborate' under Categories. Toggle the 'Remove files' to the suggested value under External User.
