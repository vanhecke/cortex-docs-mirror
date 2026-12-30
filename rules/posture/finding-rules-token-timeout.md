# Token Timeout

ID: posture/finding-rules-token-timeout
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows to specify the maximum lifespan for access tokens. Recommended Value: Should be one of these values: [ 5 minutes ], [ 10 minutes ], [ 20 minutes ], [ 30 minutes ]

## Response

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Access Management'. Click on 'Auth modules'. Click on the 'Common Settings' link from the right. Navigate to the 'Settings' tab. Select the suggested value for the 'Token Timeout' dropdown. Click on the 'Save' button.
