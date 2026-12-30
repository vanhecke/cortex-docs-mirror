# A gateway goes offline for minutes

ID: posture/finding-rules-a-gateway-goes-offline-for-minutes
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends an alert if any gateway Access point is unreachable from the dashboard for the configured number of minutesPlease note that the Access point may still be functioning, this only indicates that it is unable to contact the dashboardA "gateway online" alert is only sent if the gateway comes online within 60 minutes of the "gateway offline" alert. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for '"A gateway goes offline for minutes"' checkbox. Click on 'Save' button.
