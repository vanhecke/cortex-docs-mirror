# any port changes link speed

ID: posture/finding-rules-any-port-changes-link-speed
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends an alert if the switch port specified renegotiates or fails over to another link speed. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'any port changes link speed' checkbox. Click on 'Save' button.
