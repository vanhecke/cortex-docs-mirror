# A switch goes offline for

ID: posture/finding-rules-a-switch-goes-offline-for
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends an alert if a switch is unreachable from the dashboard for the configured number of minutes. Please note that the switch may still be functioning, this only indicates that it is unable to contact the dashboard.A "switch online" alert is only sent if the switch comes online within 60 minutes of the "switch offline" alert. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'A switch goes offline for' checkbox. Click on 'Save' button.
