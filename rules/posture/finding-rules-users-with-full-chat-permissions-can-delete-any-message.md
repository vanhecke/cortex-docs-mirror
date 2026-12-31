# Users with full chat permissions can delete any message
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001607
FType: Users with full chat permissions can delete any message is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/users-with-full-chat-permissions-can-delete-any-message

## Description

Use this setting to let users with full chat permissions delete any group or meeting chat message. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Users with full chat permissions can delete any message" to select the recommended value. Click on "Save".
