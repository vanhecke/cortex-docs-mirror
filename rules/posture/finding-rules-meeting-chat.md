# Meeting chat

ID: posture/finding-rules-meeting-chat
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls which meeting attendees can participate in the meeting chat. When turned off for anonymous participants, they can't read the chat or post messages. Read more about how to Manage chat in Microsoft Teams meetings. Recommended Value: Should be equal to [ EnabledExceptAnonymous ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting engagement" section and click to expand. Go to the dropdown "Meeting chat" to select the recommended value. Click on "Save".
