# Enable session timeout for client users for Zoom

ID: posture/finding-rules-enable-session-timeout-for-client-users-for-zoom
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set session timeouts for Zoom client users to automatically log them out after inactivity, reducing unauthorized access risks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Sign in to the Zoom Dashboard In the navigation menu, click Advanced, then Security. Enable Set period for inactivity on Zoom client (minutes) with maximum value of 120 minutes. Click ‘Save’ to confirm.
