# Enable web session timeout for web users for Dropbox

ID: posture/finding-rules-enable-web-session-timeout-for-web-users-for-dropbox
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set session timeouts for Dropbox web users to log them out after inactivity, reducing unauthorized access risks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: How to require session policies for Dropbox users Sign in to dropbox.com with your admin credentials. Click Admin Console. Click Settings. Under Additional Settings, click Web session control. Set the setting next to Fixed session length to 1 week or less. It is also suggested, but not mandatory for compliance, to set the setting next to Idle session length to 30 minutes or less. Click Save changes.
