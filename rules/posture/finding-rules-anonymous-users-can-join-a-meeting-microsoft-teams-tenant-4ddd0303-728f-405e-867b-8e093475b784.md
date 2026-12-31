# Anonymous users can join a meeting
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001451
FType: Anonymous users can join a meeting is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anonymous-users-can-join-a-meeting-microsoft-teams-tenant-4ddd0303-728f-405e-867b-8e093475b784

## Description

When this setting is on, anyone can join Teams meetings, including Teams users in other organizations that aren't on your allowed domains list. If anonymous join is turned off in org-wide meeting settings, anonymous users can't join any meetings, regardless of what you set here. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Meeting Policies'. Click on 'Global (Org-wide default)' policy name. Navigate to 'Meeting join and lobby' section. Toggle the 'Anonymous users can join a meeting' to suggested value. Click on 'Save' button.
