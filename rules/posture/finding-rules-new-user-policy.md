# New User policy

ID: posture/finding-rules-new-user-policy
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Determines how new, unregistered users are treated during authentication. Admins can choose to allow, deny, or enroll users on first login. Helps manage onboarding securely. Useful for avoiding unauthorized access. Recommended Value: Should be equal to [ Require enrollment ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on Policies in the navigation menu. (This step applies to both existing and new policies.). Navigate to the New User Policy. Select Require Enrollment to enforce device or user enrollment before granting access.
