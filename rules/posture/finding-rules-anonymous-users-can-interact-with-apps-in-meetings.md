# Anonymous users can interact with apps in meetings

ID: posture/finding-rules-anonymous-users-can-interact-with-apps-in-meetings
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When On, anonymous participants can interact with apps in Teams meetings as long as the app is enabled in a Teams apps permission policy. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting settings". Scroll down to "Participants" section and expand by clicking on it. Toggle the "Anonymous users can interact with apps in meetings" to recommended value. Click on "Save".
