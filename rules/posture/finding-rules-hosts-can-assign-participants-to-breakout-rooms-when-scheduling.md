# Hosts can assign participants to breakout rooms when scheduling
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002366
FType: Hosts can assign participants to breakout rooms when scheduling is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hosts-can-assign-participants-to-breakout-rooms-when-scheduling

## Description

Whether the host can assign participants to breakout rooms when scheduling. This feature is only available in version 4.5.0 or higher. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)", find the setting "Breakout room". Toggle the setting.
