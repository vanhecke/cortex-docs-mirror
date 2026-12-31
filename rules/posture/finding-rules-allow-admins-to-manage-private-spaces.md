# Allow admins to manage private spaces
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CLICKUP_ACCOUNT
FID: 160002590
FType: Request Access is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-admins-to-manage-private-spaces

## Description

This setting allows admins to transfer ownership and add and remove people from private Spaces. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile icon' at the bottom left corner. Click on any workspace. Click on the 'Settings' option. Click on the 'Security & Permissions' option from the left panel. Navigate to the 'Advanced permissions' section. Select the suggested value for the 'Allow admins to manage private Spaces' toggle button. Click the 'Send Email' button on the confirmation popup.
