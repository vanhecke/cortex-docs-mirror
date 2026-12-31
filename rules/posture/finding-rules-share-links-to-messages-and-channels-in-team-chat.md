# Share links to messages and channels in Team Chat
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002340
FType: Share links to messages and channels in Team Chat is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/share-links-to-messages-and-channels-in-team-chat

## Description

Share links to messages and channels in Team Chat. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Look for a setting related to "Sharing" or "Security." In older versions of Zoom, there was a setting called "Share links to messages and channels in Team Chat" under the "Security" section. However, this is often enabled by default and not visible as a toggle anymore.
