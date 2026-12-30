# Enable client generated scripts sandbox for ServiceNow

ID: posture/finding-rules-enable-client-generated-scripts-sandbox-for-servicenow
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable a sandbox environment for client-generated scripts in ServiceNow to isolate and secure script execution. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.script.use.sandbox' as true. For setting ServiceNow properties, see Add system property documentation.
