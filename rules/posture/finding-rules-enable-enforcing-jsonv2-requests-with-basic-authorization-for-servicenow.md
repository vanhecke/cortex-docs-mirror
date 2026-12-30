# Enable enforcing JSONv2 requests with basic authorization for ServiceNow

ID: posture/finding-rules-enable-enforcing-jsonv2-requests-with-basic-authorization-for-servicenow
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enforce basic authorization for JSONv2 requests in ServiceNow to ensure secure API interactions. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.basicauth.required.jsonv2' as true. For setting ServiceNow properties, see Add system property documentation.
