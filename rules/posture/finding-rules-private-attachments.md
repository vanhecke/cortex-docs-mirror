# Private attachments
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CLICKUP_ACCOUNT
FID: 160002591
FType: Make new Spaces private is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/private-attachments

## Description

This setting allows making attachment links automatically expire an hour after the link has been generated. It also allows new links to be developed for an attachment each time a task has been opened or exported to ensure that no unwanted links remain accessible after the user's work is complete. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile icon' at the bottom left corner. Click on any workspace. Click on the 'Settings' option. Click on the 'Security & Permissions' option from the left panel. Navigate to the 'Advanced permissions' section. Select the suggested value for the 'Private attachments' toggle button.
