# Show the Zoom desktop application when sharing screens
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002360
FType: Show the Zoom desktop application when sharing screens is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/show-the-zoom-desktop-application-when-sharing-screens

## Description

Show the Zoom desktop application when sharing screens. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Sign in to the Zoom web portal (zoom.us) as an admin (if you want to enable it for all users) or as a regular user (to enable it for yourself). Go to Settings. Click the Meeting tab. Under "In Meeting (Basic)", find the setting "Show Zoom windows during screen share". Toggle this setting.
