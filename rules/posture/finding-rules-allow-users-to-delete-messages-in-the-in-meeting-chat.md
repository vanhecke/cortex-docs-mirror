# Allow users to delete messages in the in-meeting chat
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002414
FType: Allow users to delete messages in the in-meeting chat is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-delete-messages-in-the-in-meeting-chat

## Description

If the value of this field is set to true, allow users to delete messages in the in-meeting chat. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Find the "Allow users to delete messages in the in-meeting chat" setting under "In Meeting (Basic)". Toggle the setting.
