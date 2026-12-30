# User Session Timeout

ID: posture/finding-rules-user-session-timeout
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set the maximum web session timeout users can configure within their user preferences. Users' preferences will only be updated to match this value if their current choice is higher. Recommended Value: Should be one of these values: [ 5 Minutes ], [ 15 Minutes ], [ 30 Minutes ]

## Response

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Policies' tab. Select the suggested value from 'User Session Timeout' dropdown list.
