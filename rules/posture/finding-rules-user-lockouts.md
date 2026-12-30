# User lockouts

ID: posture/finding-rules-user-lockouts
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Okta admins may want to enable or disable lockout emails for their end-users. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the admin email notifications section, click on "Edit," then go to the global notifications. Checkbox for user lockouts. Click, save.
