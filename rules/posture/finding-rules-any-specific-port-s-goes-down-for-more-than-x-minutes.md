# Any/specific port(s) goes down for more than (x) minutes

ID: posture/finding-rules-any-specific-port-s-goes-down-for-more-than-x-minutes
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends an alert if the switch port(s) specified goes down for more than the configured number of minutes. A "port connected" email is sent if the port comes up within 60 minutes after the "port disconnected" email was sent. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for '"Any/specific port(s) goes down for more than (x) minutes"' checkbox. Click on 'Save' button.
