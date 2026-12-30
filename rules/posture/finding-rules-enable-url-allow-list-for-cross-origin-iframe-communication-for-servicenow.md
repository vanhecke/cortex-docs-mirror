# Enable URL allow list for cross-origin iframe communication for ServiceNow

ID: posture/finding-rules-enable-url-allow-list-for-cross-origin-iframe-communication-for-servicenow
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Configure a URL allow list for cross-origin iframe communication in ServiceNow to control and secure iframe interactions. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.ui.concourse.onmessage_enforce_same_origin' as true. For setting ServiceNow properties, see Add system property documentation.
