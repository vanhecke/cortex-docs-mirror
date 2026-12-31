# Allow users to request access to board
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002566
FType: Allow users to request access to board is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-request-access-to-board

## Description

If enabled, all users in the account will be able to request access to boards they are not members of from a button located under all available workspaces in the Home Dashboard. The setting lets you select who in the account will receive the access requests — Workspace managers (of the board the user wants access to), Owners, Specific users, Point of Contact (POC) users*, or Users with specific roles**. When the security setting is disabled, users will not see the access request button. Recommended Value: Should be equal to [ Workspace managers ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Allow users to request access to board' section. Toggle the 'Allow users to request access to board' to the suggested value.
