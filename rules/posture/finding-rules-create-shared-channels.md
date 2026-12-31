# Create shared channels
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001476
FType: Create shared channels is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/create-shared-channels

## Description

When On, team owners can create shared channels for people within and outside the organization. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Team policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Create shared channels' to suggested value. Click on 'Apply' button.
