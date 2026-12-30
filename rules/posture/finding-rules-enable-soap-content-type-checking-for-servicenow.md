# Enable SOAP content type checking for ServiceNow

ID: posture/finding-rules-enable-soap-content-type-checking-for-servicenow
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enforce content type checking for SOAP requests in ServiceNow to ensure data integrity and security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.soap.require_content_type_xml' as true. For setting ServiceNow properties, see Add system property documentation.
