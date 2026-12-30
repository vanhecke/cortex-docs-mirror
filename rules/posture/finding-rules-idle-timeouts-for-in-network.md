# Idle Timeouts for In network

ID: posture/finding-rules-idle-timeouts-for-in-network
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows to specify how long a Webex App for web user's session can stay idle before they're signed out. This applies to in network and off network Webex App for web users. Recommended Value: Should be equal to [ 30 Minutes ]

## Response

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Idle Timeouts' section. Enable the toggle button of 'Webex Web client idle Timeout'. Select the suggested value for the 'In network' drop-down.
