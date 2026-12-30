# Users with admin permission redundancy

ID: posture/finding-rules-users-with-admin-permission-redundancy
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Account should have at least 2 users with admin capabilities to avoid dependency. Also, if there is only one user with these essential capabilities, he or she can perform malicious activity without the possibility of being discovered by another admin. Recommended Value: At least [ 2 ]

## Response

Remediation Instructions: Log into the application. Click on 'Administration' option from the top panel. Navigate to 'Users and Roles' section. Click on 'Users' tab and check Number of admin users.
