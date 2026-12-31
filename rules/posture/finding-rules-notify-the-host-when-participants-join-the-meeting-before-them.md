# Notify the host when participants join the meeting before them
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002351
FType: Notify the host when participants join the meeting before them is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notify-the-host-when-participants-join-the-meeting-before-them

## Description

Notify the host when participants join the meeting before them. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in. Click "Settings" in the left-hand navigation menu. Click the "Meeting" tab. Scroll down to the "Email Notification" section. Find the setting "When attendees join meeting before host". Toggle the setting ON (blue) to receive notifications or OFF (gray) to disable them.
