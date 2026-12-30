# A camera goes offline for minutes

ID: posture/finding-rules-a-camera-goes-offline-for-minutes
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends an alert if a camera is unreachable from the dashboard for the configured number of minutes. Please note that the camera may still be functioning, this only indicates that it is unable to contact the dashboard.A "camera online" alert is only sent if the camera comes online within 60 minutes of the "camera offline" alert. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for '"A camera goes offline for minutes"' checkbox. Click on 'Save' button.
