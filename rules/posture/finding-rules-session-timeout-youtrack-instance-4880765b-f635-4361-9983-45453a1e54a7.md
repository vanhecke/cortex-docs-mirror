# Session Timeout

ID: posture/finding-rules-session-timeout-youtrack-instance-4880765b-f635-4361-9983-45453a1e54a7
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows to specify the duration for a session can remain idle before YouTrack terminates it automatically. Recommended Value: Should be one of these values: [ 10 minutes ], [ 30 minutes ]

## Response

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Access Management'. Click on 'Auth modules'. Click on the 'Common Settings' link from the right. Navigate to the 'Settings' tab. Select the suggested value for the 'Session Timeout' dropdown. Click on the 'Save' button.
