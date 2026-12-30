# Anonymous users and dial-in callers can start a meeting

ID: posture/finding-rules-anonymous-users-and-dial-in-callers-can-start-a-meeting
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When this setting is turned on, anonymous users and dial-in callers can start a meeting without someone in attendance. When this setting is off, they must wait in the lobby until someone in your organization, a guest, or a user from a trusted organization starts the meeting. This setting only works if Anonymous users can join a meeting is turned on in both the org-wide meeting settings and in this meeting policy and Who can bypass the lobby is set to Everyone. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Meeting Policies'. Click on 'Global (Org-wide default)' policy name. Navigate to 'Meeting join and lobby' section. Toggle the 'Anonymous users and dial-in callers can start a meeting' to suggested value. Click on 'Save' button.
