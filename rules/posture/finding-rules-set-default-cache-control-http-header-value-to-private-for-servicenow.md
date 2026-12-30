# Set default cache-control HTTP header value to private for ServiceNow

ID: posture/finding-rules-set-default-cache-control-http-header-value-to-private-for-servicenow
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure the default cache-control HTTP header to private in ServiceNow to prevent caching of sensitive information. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.http.cache_control' as private. For setting ServiceNow properties, see Add system property documentation.
