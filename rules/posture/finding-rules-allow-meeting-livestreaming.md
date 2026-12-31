# Allow meeting livestreaming
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002358
FType: Allow meeting livestreaming is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-meeting-livestreaming

## Description

Whether to allow livestreaming. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Meeting" tab. Under "In Meeting (Advanced)," find "Allow livestreaming of meetings". Toggle this setting ON (blue) to enable livestreaming or OFF (gray) to disable it. If you enable livestreaming, you'll see checkboxes for different platforms (e.g., Facebook, YouTube, Workplace by Meta, Custom Live Streaming Service). Select the platforms you want to allow.
