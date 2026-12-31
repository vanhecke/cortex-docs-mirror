# People who can modify user groups
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001951
FType: People who can modify user groups is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/people-who-can-modify-user-groups

## Description

This setting configures permission to modify user groups. Recommended Value: Should be one of these values: [ Workspace Owners and Admins only ], [ Workspace Owners only ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on the 'Workspace ' option from the left panel. Click on any workspace on the workspace listing page. Click on 'Manage' from the top right corner and click on the 'Settings' option from the drop-down. Click on the 'Permissions' tab. Navigate to 'User groups' section and click on the 'Expand' button. Select the suggested value for the 'People who can modify user groups' drop-down. Click on the 'Save' button. Note: Follow steps from 3 to 9 for every workspace under organization.
