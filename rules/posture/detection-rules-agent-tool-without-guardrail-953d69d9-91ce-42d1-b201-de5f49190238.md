# Agent Tool without Guardrail

ID: posture/detection-rules-agent-tool-without-guardrail-953d69d9-91ce-42d1-b201-de5f49190238
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified agent tools that are operating without any guardrail configuration. Guardrails are platform-specific safety mechanisms — such as system instructions, topic restrictions, content filters, or role definitions — that constrain tool behavior. Without guardrails, tools may produce harmful outputs or be exploited to perform unauthorized actions on behalf of users.

## Response

Remediation Instructions: Navigate to the agent tool's management page. Select the agent that owns the affected tool. Locate the platform-specific field used to define tool behavior (e.g., Instructions, System Prompt, Role, or Description). Add explicit behavioral boundaries, scope restrictions, and safety instructions to define the tool's guardrail. Save and publish the updated tool configuration.
