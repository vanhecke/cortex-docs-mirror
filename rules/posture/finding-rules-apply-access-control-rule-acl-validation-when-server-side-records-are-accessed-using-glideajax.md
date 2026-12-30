# Apply access control rule (ACL) validation when server-side records are accessed using GlideAjax APIs within a client script for ServiceNow

ID: posture/finding-rules-apply-access-control-rule-acl-validation-when-server-side-records-are-accessed-using-glideajax
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enforce ACL validation for server-side records accessed via GlideAjax APIs in ServiceNow to ensure proper authorization. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Set the following property 'glide.script.secure.ajaxgliderecord' as true. For setting ServiceNow properties, see Add system property documentation.
