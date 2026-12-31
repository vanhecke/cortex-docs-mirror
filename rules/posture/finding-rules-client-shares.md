# Client Shares
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002813
FType: Client Shares is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/client-shares

## Description

All clients who have download access to a particular folder have a Send button that allows them to send any files in the folder to a third-party recipient. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Advanced Preferences' option from the extended left panel. Click on 'Permissions'. Navigate to 'Client Shares'. Select the suggested value for 'Allow clients to share files'. Click on 'Save' button.
