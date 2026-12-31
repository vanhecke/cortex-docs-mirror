# Require admin approval for adding external users in group chats and channels
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002348
FType: Admin approval for adding external users in group chats and channels is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-admin-approval-for-adding-external-users-in-group-chats-and-zoom-account-3bceb574

## Description

Require admin approval for adding external users in group chats and channels. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Team Chat Management" then "External Connections." Go to the "Connections" tab. Locate the account you want to configure settings for and click the ellipses icon (...), then click "Edit account settings." Enable the setting "Require admin approval to add users from this account to chats and channels."
