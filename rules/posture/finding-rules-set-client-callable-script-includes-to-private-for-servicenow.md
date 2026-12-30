# Set client-callable script includes to private for ServiceNow

ID: posture/finding-rules-set-client-callable-script-includes-to-private-for-servicenow
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure client-callable script includes as private in ServiceNow to restrict access and enhance security. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.script.ccsi.ispublic' as false. For setting ServiceNow properties, see Add system property documentation.
