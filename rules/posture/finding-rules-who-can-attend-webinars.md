# Who can attend webinars
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001489
FType: Who can attend webinars is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-can-attend-webinars

## Description

When On, all attendees can attend webinars. Recommended Value: Should be equal to [ EveryoneInCompanyExcludingGuests ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Events policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Who can attend webinars' to suggested value. Click on 'Save' button.
