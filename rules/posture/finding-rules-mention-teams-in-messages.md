# Mention teams in messages
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001626
FType: Mention teams in messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mention-teams-in-messages

## Description

This setting allows team members to mention teams in messages. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Manage teams". Click on the team from the list to change its configuration. Click on "Edit" button beside "Mentions". Toggle the switch "Mention teams in messages" to select the recommended value. Click on "Apply".
