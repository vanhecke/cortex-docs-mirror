# Lock: Allow users to record voice messages that can be sent in direct messages or group conversations.
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002468
FType: Allow users to record voice messages that can be sent in direct messages or group conversations. is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-allow-users-to-record-voice-messages-that-can-be-sent-in-direct-messages-or-group

## Description

Allow users to record voice messages that can be sent in direct messages or group conversations. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Team Chat tab). Find the "Voice Message" setting. Toggle the setting.
