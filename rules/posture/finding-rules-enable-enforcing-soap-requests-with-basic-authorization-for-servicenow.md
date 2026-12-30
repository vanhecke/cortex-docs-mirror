# Enable enforcing SOAP requests with basic authorization for ServiceNow

ID: posture/finding-rules-enable-enforcing-soap-requests-with-basic-authorization-for-servicenow
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Require basic authorization for SOAP requests in ServiceNow to secure web service communications. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.basicauth.required.soap' as true. For setting ServiceNow properties, see Add system property documentation.
