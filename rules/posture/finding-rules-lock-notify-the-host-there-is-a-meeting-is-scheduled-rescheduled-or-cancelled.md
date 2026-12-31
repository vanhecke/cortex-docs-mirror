# Lock: Notify the host there is a meeting is scheduled, rescheduled, or cancelled
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002475
FType: Notify the host there is a meeting is scheduled, rescheduled, or cancelled is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-notify-the-host-there-is-a-meeting-is-scheduled-rescheduled-or-cancelled

## Description

Notify the host there is a meeting is scheduled, rescheduled, or cancelled. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Meeting tab. Under "Email Notification," ensure the following settings are toggled.
