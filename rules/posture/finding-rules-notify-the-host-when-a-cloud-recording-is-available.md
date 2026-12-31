# Notify the host when a cloud recording is available
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002350
FType: Notify the host when a cloud recording is available is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notify-the-host-when-a-cloud-recording-is-available

## Description

Whether to notify the host when a cloud recording is available. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in. You don't need admin credentials for this, as it's a user-level setting. Click "Settings" in the left-hand navigation menu. Click the "Meeting" tab. Scroll down to the "Email Notification" section. Find the setting "When a cloud recording is available". Toggle the setting ON (blue) to receive notifications or OFF (gray) to disable them.
