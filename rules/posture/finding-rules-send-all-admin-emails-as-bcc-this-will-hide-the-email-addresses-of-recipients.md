# Send all admin emails as BCC. This will hide the email addresses of recipients.

ID: posture/finding-rules-send-all-admin-emails-as-bcc-this-will-hide-the-email-addresses-of-recipients
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Send all admin emails to be sent as BCC; this will hide the email addresses of recipients. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" and go to the Global notifications. Checkbox: Send all admin emails as BCC. This will hide the email addresses of the recipients. Click save.
