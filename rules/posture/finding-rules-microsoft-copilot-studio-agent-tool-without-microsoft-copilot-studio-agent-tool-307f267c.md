# Microsoft Copilot Studio Agent Tool without Delegated Permissions

ID: posture/finding-rules-microsoft-copilot-studio-agent-tool-without-microsoft-copilot-studio-agent-tool-307f267c
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies an agent tool that is operating without delegated authentication. This configuration means the tool uses maker credentials instead of end-user credentials, potentially granting users indirect access to resources they would not normally be authorized to access.
