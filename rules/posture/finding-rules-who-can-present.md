# Who can present

ID: posture/finding-rules-who-can-present
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls who can be a presenter in Teams meetings. Organizers and co-organizers can change this when they set up Teams meetings. Recommended Value: Should be equal to [ OrganizerOnlyUserOverride ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Content sharing" section and click to expand. Use the dropdown "Who can present" to select the recommended value. Click on "Save".
