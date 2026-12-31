# Who can join scheduled live events
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001547
FType: Who can join scheduled live events is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-can-join-scheduled-live-events

## Description

This setting restricts who can attend live events. Teams permission types are updated based on the selection. For PowerShell, the Set-CsTeamsMeetingBroadcastPolicy cmdlet with -BroadcastAttendeeVisibilityMode gives the options to also use EveryoneInCompanyAndExternal or InvitedUsersInCompanyAndExternal. Recommended Value: Should be equal to [ InvitedUsersInCompany ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Live events policies". Click on "Global (Org-wide default)" policy. From the dropdown "Who can join scheduled live events" select the recommended value. Click on "Save".
