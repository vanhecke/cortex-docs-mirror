# Enable session activity timeout for ServiceNow

ID: posture/finding-rules-enable-session-activity-timeout-for-servicenow
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure session activity timeouts in ServiceNow to log users out after a period of inactivity, improving security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.ui.session_timeout' as 60 or below. For setting ServiceNow properties, see Add system property documentation.
