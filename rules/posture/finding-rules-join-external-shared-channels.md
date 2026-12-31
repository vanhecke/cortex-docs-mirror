# Join external shared channels
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001477
FType: Join external shared channels is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/join-external-shared-channels

## Description

When On, users and teams can be invited to external shared channels, if Microsoft Entra cross-tenant access settings are configured. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Teams' from left panel. Click on 'Team policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Join external shared channels' to suggested value. Click on 'Apply' button.
