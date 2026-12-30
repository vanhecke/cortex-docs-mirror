# Maximum file size for external users

ID: posture/finding-rules-maximum-file-size-for-external-users
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Maximum file size that external users can upload. Recommended Value: Should be equal to [ 50 ]

## Response

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Account Management" then "Account Settings". Click the "Team Chat" tab. Under "Sharing", ensure "Users can share files in chats and channels" is enabled. Below that, find "Maximum file size". Check the box next to "Maximum file size". Enter the desired maximum file size in MB (up to 1 GB). Crucially, click the "Restrict for External Contacts" link. This will open a separate setting specifically for external users. Check the box next to "Maximum file size" under the "Restrict for External Contacts" section.
