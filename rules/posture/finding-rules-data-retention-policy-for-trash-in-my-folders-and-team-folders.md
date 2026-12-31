# Data retention policy for Trash in My Folders and Team Folders
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002979
FType: Data retention policy for Trash in My Folders and Team Folders is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/data-retention-policy-for-trash-in-my-folders-and-team-folders

## Description

As an extra layer of data security, once items in the Trash are deleted, they will be temporarily moved to Deleted Items in the Admin Console before they get permanently deleted. Recommended Value: Should be equal to [ Never delete Items (Default) ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Data Retention' option. Select the 'Data retention policy for Trash in My Folders and Team Folders' to the suggested value.
