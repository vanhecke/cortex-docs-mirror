# Team owners can delete sent messages
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001485
FType: Team owners can delete sent messages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-owners-can-delete-sent-messages

## Description

This setting allows team owners to delete sent messages. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Manage Teams'. Click on team name. Click on settings tab. Click on 'Edit' beside member permissions. Under 'Message permissions' toggle the 'Team owners can delete sent messages' to suggested value. Click on 'Apply' button.
