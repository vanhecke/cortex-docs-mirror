# Lock: Notify host and participants when the meeting is cancelled
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002474
FType: Notify host and participants when the meeting is cancelled is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-notify-host-and-participants-when-the-meeting-is-cancelled

## Description

Notify host and participants when the meeting is cancelled. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "Email Notification," find "When a meeting is cancelled." Toggle this setting.
