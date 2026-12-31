# Generate a passcode when scheduling webinars
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002466
FType: Generate a passcode when scheduling webinars is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/generate-a-passcode-when-scheduling-webinars

## Description

Whether to generate a passcode when scheduling webinars. Participants must use the generated passcode to join the scheduled webinar. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us). Go to Account Management > Account Settings > Webinar tab. Under "Security", find "Require a passcode for scheduling new webinars". Toggle this setting.
