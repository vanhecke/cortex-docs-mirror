# Channel meeting scheduling

ID: posture/finding-rules-channel-meeting-scheduling
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, meeting organizers allow users to schedule channel meetings within channels that the users belong to. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting scheduling" section and click to expand. Toggle the "Channel meeting scheduling" switch to recommended value. Click on "Save".
