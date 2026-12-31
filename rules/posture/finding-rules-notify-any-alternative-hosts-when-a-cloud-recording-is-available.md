# Notify any alternative hosts when a cloud recording is available
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002353
FType: Notify any alternative hosts when a cloud recording is available is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notify-any-alternative-hosts-when-a-cloud-recording-is-available

## Description

Whether to notify any alternative hosts when a cloud recording is available. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in. You can do this either as a regular user (to change your own settings) or as an admin (to change the setting for all users in your account). Click "Settings" in the left-hand navigation menu. Click the "Meeting" tab. Scroll down to the "Email Notification" section. Find the setting "When a cloud recording is available". Make sure this main toggle is ON. Below that, you'll see the option "Send a copy to the Alternative Hosts". Check the box next to "Send a copy to the Alternative Hosts" to enable notifications for alternative hosts.
