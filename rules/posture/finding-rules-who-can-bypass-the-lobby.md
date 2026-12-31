# Who can bypass the lobby
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001453
FType: Who can bypass the lobby is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/who-can-bypass-the-lobby

## Description

Controls who can join a meeting directly and who must wait in the lobby until they're admitted. This setting controls the default value of who can bypass the lobby in Meeting options; organizers and co-organizers can change this setting when they set up Teams meetings. Recommended Value: Should be equal to [ InvitedUsers ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Meeting Policies'. Click on 'Global (Org-wide default)' policy name. Navigate to 'Meeting join and lobby' section. Select suggested value for 'Who can bypass the lobby' dropdown. Click on 'Save' button.
