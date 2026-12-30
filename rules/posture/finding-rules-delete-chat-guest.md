# Delete chat (Guest)

ID: posture/finding-rules-delete-chat-guest
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow guests to delete entire chat threads (for themselves). Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click and navigate to "Guest access". Scroll down to "Messaging" section. Toggle the "Delete chat" switch to recommended value. Click on "Save".
