# Who can send and receive files in chats and channels
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002330
FType: Who can send and receive files in chats and channels is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-can-send-and-receive-files-in-chats-and-channels

## Description

Specify who can send and receive files in chats and channels. When disabled, users can still take and share screenshots. Recommended Value: Should be equal to [ account ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing," find "Users can share files in chats and channels." Check if the toggle is enabled (blue) or disabled (gray).
