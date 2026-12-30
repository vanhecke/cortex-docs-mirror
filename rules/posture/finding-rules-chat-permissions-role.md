# Chat permissions role

ID: posture/finding-rules-chat-permissions-role
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Defines the supervised chat role of a user. Recommended Value: Should be equal to [ Restricted ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Use the dropdown "Chat permission role" to select the recommended value. Click on "Save".
