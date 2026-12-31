# External user can share tasks, projects, and folders
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002911
FType: External user can share tasks, projects, and folders is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/external-user-can-share-tasks-projects-and-folders

## Description

This setting allows external user sharing tasks, projects, and folders. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on the 'User Types' from the left panel. Click on the 'Full licenses' tab. Click on 'Sharing' under Categories. Toggle the 'Share tasks, projects, and folders' to the suggested value under External User.
