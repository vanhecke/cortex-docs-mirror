# Allow chat members to send and receive files in chats and channels
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002329
FType: Allow chat members to send and receive files in chats and channels is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-chat-members-to-send-and-receive-files-in-chats-and-channels

## Description

Allow chat members to send and receive files in chats and channels. When disabled, users can still take and share screenshots. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "In Meeting (Basic)" tab. Find "File transfer". Check if the toggle is enabled (blue) or disabled (gray).
