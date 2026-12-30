# Disconnects and reconnects: IWA Agent

ID: posture/finding-rules-disconnects-and-reconnects-iwa-agent
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Alerts triggered by intermittent disconnections and reconnections between Okta and the Identity Web Authentication (IWA) agent. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to the Okta Admin Console using the Admin Account. Navigate to Settings > Account. In the Admin email notifications section, click on "Edit" to go to the Global notifications. Checkbox disconnects and reestablishes; IWA Agent. Click, save.
