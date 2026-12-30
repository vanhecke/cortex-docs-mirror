# Require admin approval for adding external users in group chats and channels

ID: posture/finding-rules-require-admin-approval-for-adding-external-users-in-group-chats-and-zoom-account-6ffaa7ca
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Require admin approval for adding external users in group chats and channels * 1 - Send requests directly to all approvers * 2 - Send requests to a specific channel. Recommended Value: Should be equal to [ 2 ]

## Response

Remediation Instructions: Go to zoom.us and sign in with admin credentials. Click "Team Chat Management" then "External Connections." Go to the "Connections" tab. Locate the account you want to configure settings for and click the ellipses icon (...), then click "Edit account settings." Enable "Require admin approval to add users from this account to chats and channels." Choose either "Send requests directly to all approvers" or "Send requests to a specific channel" and select the channel if you choose the latter.
