# Enable session timeout for users for Zendesk

ID: posture/finding-rules-enable-session-timeout-for-users-for-zendesk
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure session timeouts for users in Zendesk to log them out after inactivity, enhancing security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To set an inactivity time-out period In Admin Center, click Account in the sidebar, then select Security > Advanced. On the Authentication tab, select a session expiration period for team members and end users under Session expiration. Maximum valid value is 2 hours for both. Click Save.
