# Agent without Guardrail

ID: posture/detection-rules-agent-without-guardrail-a3d52620-113e-4faa-87fe-7f1acc184f2a
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified agents that are operating without any guardrail configuration. Guardrails are platform-specific safety mechanisms — such as system instructions, topic restrictions, content filters, or role definitions — that constrain agent behavior. Without guardrails, agents may produce harmful, biased, or policy-violating outputs and are more susceptible to prompt injection and misuse.

## Response

Remediation Instructions: Navigate to the agent's management page. Select the affected agent. Locate the platform-specific field used to define agent behavior (e.g., Instructions, System Prompt, Role, or Description). Add explicit behavioral boundaries, topic restrictions, and safety instructions to define the agent's guardrail. Save and publish the updated agent configuration.
