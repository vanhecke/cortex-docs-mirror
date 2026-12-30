# Self Destruct

ID: posture/finding-rules-self-destruct
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When self-destruct is triggered on a device, users with mobile push notifications enabled might receive a piece of information referencing a Poison Pill activation. Recommended Value: Should be one of these values: [ 60 days ], [ 90 days ]

## Response

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Configure Device Security'. Navigate to 'Custom'. Select the suggested value from the 'Accounts are automatically removed' dropdown. Click on 'Save' button.
