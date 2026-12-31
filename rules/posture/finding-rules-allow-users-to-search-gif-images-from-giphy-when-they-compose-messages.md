# Allow users to search GIF images from GIPHY when they compose messages
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002346
FType: Allow users to search GIF images from GIPHY when they compose messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-search-gif-images-from-giphy-when-they-compose-messages

## Description

Whether to allow users to search GIF images from GIPHY when they compose messages. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing," find "Allow users to use GIFs from GIPHY". Toggle this setting to ON (blue) to allow GIF searching or OFF (gray) to disable it.
