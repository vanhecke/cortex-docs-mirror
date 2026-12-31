# Guests can add and edit channels
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001483
FType: Guests can add and edit channels is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/guests-can-add-and-edit-channels

## Description

This setting allows guests to add and edit channels. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Manage Teams'. Click on team name. Click on settings tab. Click on 'Edit' beside guest permissions. Under 'Guest permissions' toggle the 'Guests can add and edit channels' to suggested value. Click on 'Apply' button.
