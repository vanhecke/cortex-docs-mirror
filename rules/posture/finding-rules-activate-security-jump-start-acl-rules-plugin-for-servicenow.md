# Activate security jump start (ACL rules) plugin for ServiceNow

ID: posture/finding-rules-activate-security-jump-start-acl-rules-plugin-for-servicenow
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable the security jump start plugin in ServiceNow to quickly set up and enforce ACL rules. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: If this plugin is not activated on your instance, contact ServiceNow Support. Activating the plugin at this point might modify security access to tables already in use in a production environment. If an administrator is interested in the new ACL rules the plugin provides, you can manually create one or more of them in an existing instance if needed. This list of ACLs may be used as a guideline in that case.
