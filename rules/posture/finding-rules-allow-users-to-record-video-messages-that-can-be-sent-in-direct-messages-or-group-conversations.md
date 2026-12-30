# Allow users to record video messages that can be sent in direct messages or group conversations

ID: posture/finding-rules-allow-users-to-record-video-messages-that-can-be-sent-in-direct-messages-or-group-conversations
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow users to record video messages that can be sent in direct messages or group conversations. If the file share setting is disabled, they will not be able to record and send video messages. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing," ensure "Users can share files in chats and channels" is enabled. This is a prerequisite for video messages. If file sharing is disabled, users will not be able to send video messages.
