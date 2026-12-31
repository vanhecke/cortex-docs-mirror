# File Type Exclusion Policy
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002843
FType: File Type Exclusion Policy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/file-type-exclusion-policy

## Description

This policy specifies file types to be excluded from synchronizing on desktop clients. Recommended Value: Should be equal to [ Exclude certain file types from being synced on desktop clients ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Desktop Clients & Add-ins' section under policies. Click on the 'Configuration' to expand. Navigate to the 'File Type Exclusion Policy'. Select the suggested value from the options listed. Enter the file type in the textbox. Click on the 'Save' button.
