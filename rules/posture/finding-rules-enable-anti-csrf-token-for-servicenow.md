# Enable anti-CSRF token for ServiceNow

ID: posture/finding-rules-enable-anti-csrf-token-for-servicenow
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Implement an anti-CSRF token in ServiceNow to protect against cross-site request forgery attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.security.use_csrf_token' as true. For setting ServiceNow properties, see Add system property documentation.
