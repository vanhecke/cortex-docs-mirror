# The primary uplink status changes

ID: posture/finding-rules-the-primary-uplink-status-changes
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Sends an alert if the status of the primary uplink changes, which could be a failover event or downed link. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Meraki Dashboard. In the left-hand menu, click Network-wide. Under Network-wide, click Configure, Then select Alerts. Select a specific site on which the value need to be edited. Select suggested value for 'The primary uplink status changes' checkbox. Click on 'Save' button.
