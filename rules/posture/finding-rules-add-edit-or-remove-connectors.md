# Add, edit, or remove connectors
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001481
FType: Add, edit, or remove connectors is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/add-edit-or-remove-connectors

## Description

This setting allows team members to add, edit, or remove connectors. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Manage Teams'. Click on team name. Click on settings tab. Click on 'Edit' beside member permissions. Under 'Message permissions' toggle the 'Add, edit, and remove connectors' to suggested value. Click on 'Apply' button.
