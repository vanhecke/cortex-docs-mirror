# Only Account Owners can create or clone workspaces and boards
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002560
FType: Only Account Owners can create or clone workspaces and boards is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-account-owners-can-create-or-clone-workspaces-and-boards

## Description

If enabled, it allows the creation of workspaces and boards only by Account Owners. If disabled, Workspace Managers will be able to create boards too. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Only Account Owners can create or copy workspaces and boards' section. Toggle the 'Only Account Owners can create or copy workspaces and boards' to the suggested value.
