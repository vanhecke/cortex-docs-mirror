# Enable script request authorization for ServiceNow

ID: posture/finding-rules-enable-script-request-authorization-for-servicenow
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enforce authorization for script requests in ServiceNow to ensure only authorized scripts are executed. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.basicauth.required.scriptedprocessor' as true. For setting ServiceNow properties, see Add system property documentation.
