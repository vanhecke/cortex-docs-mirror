# Delete sent messages (Guest)

ID: posture/finding-rules-delete-sent-messages-guest
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow guests to delete their chat messages. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Users" tab in the left panel by clicking on it. Click and navigate to "Guest access". Scroll down to "Messaging" section. Toggle the "Delete sent messages" switch to recommended value. Click on "Save".
