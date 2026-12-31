# Allow files and folders to be shared outside this team
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_WORKDRIVE_ORGANIZATION
FID: 160002958
FType: Allow files and folders to be shared outside this team is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-files-and-folders-to-be-shared-outside-this-team

## Description

This setting allows team members to share files and folders with external users using email addresses, download links, embed codes, and external share links. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right corner. Click on Admin Console. Click on 'Settings' from the left panel. Click on the 'Sharing' option. Navigate to the 'Allow files and folders to be shared outside this team' section. Toggle the 'Allow files and folders to be shared outside this team' to the suggested value.
