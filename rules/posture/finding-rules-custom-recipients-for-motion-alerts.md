# Custom recipients for motion alerts

ID: posture/finding-rules-custom-recipients-for-motion-alerts
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

These users should only get motion alerts and no other Meraki alerts. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'Custom recipients for motion alerts' checkbox. Click on 'Save' button.
