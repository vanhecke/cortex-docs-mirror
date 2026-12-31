# Lock: Allow users to delete messages in the in-meeting chat
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002414
FType: Allow users to delete messages in the in-meeting chat is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-allow-users-to-delete-messages-in-the-in-meeting-chat

## Description

If the value of this field is set to true, allow users to delete messages in the in-meeting chat. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "In Meeting (Basic)", find "Allow users to delete messages in the in-meeting chat". Toggle this setting.
