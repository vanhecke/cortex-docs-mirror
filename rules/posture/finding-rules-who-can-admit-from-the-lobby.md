# Who can admit from the lobby

ID: posture/finding-rules-who-can-admit-from-the-lobby
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls who can admit a user from the lobby. This sets the default value of who can admit from the lobby. Organizers and co-organizers can change this when they set up Teams meetings. Recommended Value: Should be equal to [ OrganizerAndCoOrganizersOnly ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting join & lobby" section and click to expand. Use the dropdown "Who can admit from the lobby" to select the recommended value. Click on "Save".
