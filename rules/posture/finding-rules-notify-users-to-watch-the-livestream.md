# Notify users to watch the livestream
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002417
FType: Notify users to watch the livestream is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notify-users-to-watch-the-livestream

## Description

Whether to notify users to watch the livestream. This does not apply to custom RTMP (real-time messaging protocol). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management, then Account Settings. Under "In Meeting (Advanced)", find the "Remind users to watch the live stream" setting. Toggle the "Remind users to watch the live stream" setting.
