# Allow users to record voice messages in direct messages or group conversations
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002336
FType: Allow users to record voice messages in direct messages or group conversations is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-record-voice-messages-in-direct-messages-or-group-conversations

## Description

Allow users to record voice messages that can be sent in direct messages or group conversations. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to Zoom web portal: Access your Zoom account through the web browser. Go to Account Management: Click on "Account Management" from the navigation menu. Select Account Settings: Click on "Account Settings". Navigate to Team Chat tab: Within the Account Settings, choose the "Team Chat" tab. Enable Voice Message Recording: Find the "Record voice messages" option and toggle it to "On".
