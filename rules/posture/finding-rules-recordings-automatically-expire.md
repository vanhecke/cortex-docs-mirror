# Recordings automatically expire
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001471
FType: Recordings automatically expire is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/recordings-automatically-expire

## Description

When On, meeting recordings automatically expire in the number of days shown in the Default expiration time setting. Recommended Value: At least [ 30 ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Meeting policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Recordings automatically expire' to suggested value. Click on 'Save' button.
