# Incoming Shared Folder
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002837
FType: Incoming Shared Folder is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/incoming-shared-folder

## Description

This policy is used to restrict incoming folder shares to a defined list of email domains. Recommended Value: Should be equal to [ Specific Domains ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the Policy Sets tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on 'Folder Sharing' to expand. Navigate to the 'Incoming Shared Folder'. Select the suggested value from the tab. Enter the valid domain in the text box. Click on the 'Save' button.
