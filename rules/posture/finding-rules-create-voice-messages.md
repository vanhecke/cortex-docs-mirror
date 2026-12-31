# Create voice messages
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001494
FType: Create voice messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/create-voice-messages

## Description

This setting controls whether users can leave audio messages in chats and channels. Recommended Value: Should be equal to [ ChatsOnly ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Messaging' from left panel. Click on 'Messaging policies'. Click on 'Global (Org-wide default)' policy name. Select suggested option from 'Create voice messages' dropdown menu. Click on 'Save' button.
