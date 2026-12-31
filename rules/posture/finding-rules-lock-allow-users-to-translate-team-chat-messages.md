# Lock: Allow users to translate team chat messages
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002471
FType: Allow users to translate team chat messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-allow-users-to-translate-team-chat-messages

## Description

Allow users to translate team chat messages. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to your Zoom settings (zoom.us) as an admin (Account Management > Account Settings > Team Chat tab). Under "Sharing", find "Translate messages". Toggle the "Translate messages" setting.
