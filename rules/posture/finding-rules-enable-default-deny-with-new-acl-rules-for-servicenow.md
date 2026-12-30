# Enable default deny with new ACL rules for ServiceNow

ID: posture/finding-rules-enable-default-deny-with-new-acl-rules-for-servicenow
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Set the default action to deny for new ACL rules in ServiceNow to enforce strict access control. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.sm.default_mode' as true. For setting ServiceNow properties, see Add system property documentation.
