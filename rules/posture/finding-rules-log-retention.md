# Log retention

ID: posture/finding-rules-log-retention
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Duo authentication, telephony, and administrator action log entries are retained indefinitely. Recommended Value: Should be equal to [ Never delete logs ]

## Response

Remediation Instructions: Log in to the Cisco Admin Portal using your administrator credentials. Click on the Settings tab in the navigation menu. Select Duo Mobile App from the settings options. Navigate to the Logging section. Select Never delete logs.
