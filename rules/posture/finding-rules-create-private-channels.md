# Create private channels
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001475
FType: Create private channels is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/create-private-channels

## Description

When On, team owners and members can create private channels that contain a subset of team members. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Team policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Create private channels' to suggested value. Click on 'Apply' button.
