# Lock: Allow users to search GIF images from GIPHY when they compose messages
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002346
FType: Allow users to search GIF images from GIPHY when they compose messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-allow-users-to-search-gif-images-from-giphy-when-they-compose-messages

## Description

Whether to allow users to search GIF images from GIPHY when they compose messages. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Team Chat tab). Under "Sharing," find "Search and send animated GIF images". Toggle this setting.
