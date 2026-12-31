# Report inappropriate content
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001491
FType: Report inappropriate content is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/report-inappropriate-content

## Description

This setting determines if users can report offensive messages to their admin for Communication Compliance. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Messaging' from left panel. Click on 'Messaging policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Report inappropriate content' to suggested value. Click on 'Save' button.
