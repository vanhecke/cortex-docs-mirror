# Allow users to record video messages that can be sent in direct messages or group conversations
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002337
FType: Allow users to record video messages that can be sent in direct messages or group conversations is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-record-video-messages-that-can-be-sent-in-direct-messages-or-group-conversations

## Description

Allow users to record video messages that can be sent in direct messages or group conversations. If the file share setting is disabled, they will not be able to record and send video messages. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing," ensure "Users can share files in chats and channels" is enabled. This is a prerequisite for video messages. If file sharing is disabled, users will not be able to send video messages.
