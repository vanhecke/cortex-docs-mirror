# Who can join scheduled live events

ID: posture/finding-rules-who-can-join-scheduled-live-events
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting restricts who can attend live events. Teams permission types are updated based on the selection. For PowerShell, the Set-CsTeamsMeetingBroadcastPolicy cmdlet with -BroadcastAttendeeVisibilityMode gives the options to also use EveryoneInCompanyAndExternal or InvitedUsersInCompanyAndExternal. Recommended Value: Should be equal to [ InvitedUsersInCompany ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Live events policies". Click on "Global (Org-wide default)" policy. From the dropdown "Who can join scheduled live events" select the recommended value. Click on "Save".
