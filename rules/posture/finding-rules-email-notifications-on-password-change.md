# Email Notifications on Password Change

ID: posture/finding-rules-email-notifications-on-password-change
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends email alerts to users when their password is changed to prevent unauthorized account access. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced. Scroll to the Passwords section. Check the box labeled 'Send email notification when a password is changed'. Ensure this applies to agents, admins, and end users. Click Save to confirm the setting.
