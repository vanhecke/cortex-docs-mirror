# Specify how long your messages sent in your personal channel are saved on local devices
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002345
FType: Specify how long your messages sent in your personal channel are saved on local devices is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/specify-how-long-your-messages-sent-in-your-personal-channel-are-saved-on-local-devices

## Description

Specify how long your messages sent in your personal channel are saved on local devices. If this setting is disabled, messages are never deleted locally. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. In the "Storage" section, find "Set retention period for messages on local devices". Enable this setting by toggling it ON (blue). Choose the retention period: You can select a timeframe from 1 day up to 10 years.
