# Enable absolute session timeout for ServiceNow

ID: posture/finding-rules-enable-absolute-session-timeout-for-servicenow
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set an absolute session timeout in ServiceNow to log users out after a fixed duration, regardless of activity. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.ui.user_cookie.max_life_span_in_days' below 180. For setting ServiceNow properties, see Add system property documentation.
