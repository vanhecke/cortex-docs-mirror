# Agent auto-update notifications: AD Agent

ID: posture/finding-rules-agent-auto-update-notifications-ad-agent
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Super Org admins, read-only admins, mobile admins, and app admins receive automatic agent auto-update email notifications by default. Dozens of email notifications could potentially be sent daily; to reduce the number, these admins can unsubscribe from agent auto-update email notifications. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Login to the Okta Admin Console with the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" and then go to Global notifications. Checkbox Agent auto-update notifications: AD Agent. Click "Save".
