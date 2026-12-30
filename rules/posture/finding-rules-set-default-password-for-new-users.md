# Set default password for new users

ID: posture/finding-rules-set-default-password-for-new-users
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If true, administrators can activate users with a single default passcode when adding users. This activates added users immediately without waiting for them to set their own passcode. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Go to zoom.us as an admin, then User Management > Users > Add Users. Check the box next to "Assign users a default password". Enter the default password.
