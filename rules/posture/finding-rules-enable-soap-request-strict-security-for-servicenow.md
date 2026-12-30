# Enable SOAP request strict security for ServiceNow

ID: posture/finding-rules-enable-soap-request-strict-security-for-servicenow
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Implement strict security measures for SOAP requests in ServiceNow to protect against vulnerabilities. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.soap.strict_security' as true. For setting ServiceNow properties, see Add system property documentation.
