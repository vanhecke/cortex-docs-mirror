# Enable users to override timestamps

ID: posture/finding-rules-enable-users-to-override-timestamps
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allow users to override the detection, declaration, and resolution timestamps of an incident. If an override is set, the new timestamp applies in incident search and analytics. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Go to Incidents > Settings. Go to General Incidents > Information. Toggle Override Status Timestamps to enable or disable.
