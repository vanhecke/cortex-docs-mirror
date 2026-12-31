# Workspace Access
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001944
FType: Workspace Access is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/workspace-access

## Description

Workspace access provides control over how members find and join the organization's workspace and give the right level of access while joining or viewing the workspace. Recommended Value: Should be equal to [ Invite Only ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on the 'Workspace' option from the left panel. Click on any workspace on the workspace listing page. Click on 'Manage' from the top right corner and click on the 'Settings' option from the drop-down. Click on expand button next to 'Workspace access'. Select the suggested value for 'Choose how people can find and join the workspace'. Click on the 'Save' button. Note: Follow steps from 3 to 8 for every workspace under organization.
