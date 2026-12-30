# Organization level: Idle session timeout - Inactivity period

ID: posture/finding-rules-organization-level-idle-session-timeout-inactivity-period
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows the users to sign back in after a period of inactivity. Recommended Value: Should be one of these values: [ 60 minutes ], [ 1 hours ]

## Response

Remediation Instructions: Log into the application. Click on your 'Profile icon' in the top-right corner. Select 'Admin console' from the dropdown menu. In the Admin console, click on 'Security' in the left-hand menu. Navigate to the 'Authentication' section under Security settings. Scroll down to the 'Idle session timeout' section. Toggle to enable the 'Automatically sign out inactive users' option Set the Inactivity period to 1 hour or 60 minutes.
