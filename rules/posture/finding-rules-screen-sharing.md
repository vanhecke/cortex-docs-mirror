# Screen sharing

ID: posture/finding-rules-screen-sharing
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Controls whether a user is allowed to share a desktop and a window in a Teams meeting. Read more on how to Configure desktop sharing in Microsoft Teams. Recommended Value: Should be equal to [ Disabled ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Content sharing" section and click to expand. Use the dropdown "Screen sharing" to select the recommended value. Click on "Save".
