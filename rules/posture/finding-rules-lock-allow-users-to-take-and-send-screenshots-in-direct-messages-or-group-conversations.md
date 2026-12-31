# Lock: Allow users to take and send screenshots in direct messages or group conversations
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002469
FType: Allow users to take and send screenshots in direct messages or group conversations is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-allow-users-to-take-and-send-screenshots-in-direct-messages-or-group-conversations

## Description

Allow users to take and send screenshots in direct messages or group conversations. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Team Chat tab). Find the "File Sharing" setting. Toggle the "File Sharing" setting. In the same "Team Chat" tab, find the "Record video messages" setting. Toggle the "Record video messages" setting.
