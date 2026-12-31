# Add and edit private channels
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001480
FType: Add and edit private channels is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/add-and-edit-private-channels

## Description

This setting allows team members to add and edit private channels. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Manage Teams'. Click on team name. Click on settings tab. Click on 'Edit' beside member permissions. Under 'Message permissions' toggle the 'Add and edit private channels' to suggested value. Click on 'Apply' button.
