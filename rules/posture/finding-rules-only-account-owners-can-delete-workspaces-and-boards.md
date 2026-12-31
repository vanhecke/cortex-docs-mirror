# Only Account Owners can delete workspaces and boards
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002561
FType: Only Account Owners can delete workspaces and boards is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-account-owners-can-delete-workspaces-and-boards

## Description

If disabled, Workspace Managers will be able to delete the boards that they are assigned to. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Only Account Owners can delete workspaces and boards' section. Toggle the 'Only Account Owners can delete workspaces and boards' to the suggested value.
