# Users with full chat permissions can delete any message

ID: posture/finding-rules-users-with-full-chat-permissions-can-delete-any-message
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Use this setting to let users with full chat permissions delete any group or meeting chat message. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Messaging" tab in the left panel by clicking on it. Click and navigate to "Messaging policies". Click on "Global (Org-wide default)" policy. Toggle the switch "Users with full chat permissions can delete any message" to select the recommended value. Click on "Save".
