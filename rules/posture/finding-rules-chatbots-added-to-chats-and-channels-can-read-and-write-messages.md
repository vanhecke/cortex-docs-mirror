# Chatbots added to chats and channels can read and write messages
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002328
FType: Chatbots added to chats and channels can read and write messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/chatbots-added-to-chats-and-channels-can-read-and-write-messages

## Description

Whether chatbots added to chats and channels can read and write messages. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Audio Conferencing" tab. Find "Toll-free and Fee-based Toll Call". Check if the toggle is enabled or disabled.
