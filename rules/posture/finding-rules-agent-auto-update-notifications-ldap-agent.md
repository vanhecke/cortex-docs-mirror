# Agent auto-update notifications: LDAP Agent

ID: posture/finding-rules-agent-auto-update-notifications-ldap-agent
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Superior org admins, read-only admins, mobile admins, and app admins receive automatic agent update email notifications by default. Potentially, dozens of email notifications could be sent daily. To reduce the number of notifications, these admins can unsubscribe from automatic agent update email notifications. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Okta Admin Console with the admin account. Navigate to Settings > Account. In the "Admin Email Notifications" section, click on "Edit," then go to the "Global Notifications." Checkbox Agent Auto-Update Notifications: LDAP Agent. Click "Save".
