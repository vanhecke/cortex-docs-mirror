# Data retention policy for Deleted Items in Admin Console.
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002980
FType: Data retention policy for Deleted Items in Admin Console. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/data-retention-policy-for-deleted-items-in-admin-console

## Description

Once files and folders are deleted from Deleted Items, they cannot be recovered. Recommended Value: Should be equal to [ Permanently delete after 90 Days (Default) ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Data Retention' option. Select the 'Data retention policy for Deleted Items in Admin Console' to the suggested value.
