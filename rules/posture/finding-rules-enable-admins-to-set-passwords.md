# Enable Admins to Set Passwords

ID: posture/finding-rules-enable-admins-to-set-passwords
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows administrators to set passwords for users or only trigger password resets. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced → Passwords. Locate the setting 'Allow admins to set passwords'. Uncheck the box to disable password assignment by admins. Click Save to apply changes.
