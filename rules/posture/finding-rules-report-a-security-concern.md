# Report a security concern
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001492
FType: Report a security concern is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/report-a-security-concern

## Description

This setting determines if users can report any security concern posted in message to their admin. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Messaging' from left panel. Click on 'Messaging policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Report a security concern' to suggested value. Click on 'Save' button.
