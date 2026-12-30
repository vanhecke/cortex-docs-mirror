# A warm spare failover occurs

ID: posture/finding-rules-a-warm-spare-failover-occurs
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends an alert if the primary MX of a high-availability pair fails over to the spare, or vice versa. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'A warm spare failover occurs' checkbox. Click on 'Save' button.
