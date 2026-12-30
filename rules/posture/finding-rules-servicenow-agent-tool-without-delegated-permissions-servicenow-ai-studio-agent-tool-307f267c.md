# ServiceNow Agent Tool without Delegated Permissions

ID: posture/finding-rules-servicenow-agent-tool-without-delegated-permissions-servicenow-ai-studio-agent-tool-307f267c
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies an agent tool that is operating without delegated authentication. This configuration means the tool runs as the system user instead of the end user, potentially granting users indirect access to resources they would not normally be authorized to access.
