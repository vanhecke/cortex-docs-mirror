# Enable unload request authorization for ServiceNow

ID: posture/finding-rules-enable-unload-request-authorization-for-servicenow
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Implement authorization checks for unload requests in ServiceNow to prevent unauthorized data exports. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.basicauth.required.unl' as true. For setting ServiceNow properties, see Add system property documentation.
