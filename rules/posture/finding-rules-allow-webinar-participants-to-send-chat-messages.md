# Allow webinar participants to send chat messages
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002415
FType: Allow webinar participants to send chat messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-webinar-participants-to-send-chat-messages

## Description

Whether to allow webinar participants to send chat messages. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Find the "Chat" setting under "In Webinar". Ensure the main "Chat" setting is toggled ON (blue). Look for the dropdown menu labeled "Attendees can chat with". This controls who attendees (participants) can send messages to.
