# Agent without Authentication

ID: posture/detection-rules-agent-without-authentication-7a1612aa-4451-437e-8369-48640d52aa51
Severity: Critical
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

We've identified an agent that currently operates without any configured authentication mechanism. This lack of authentication presents a critical vulnerability, leaving the agent and potentially the applications it connects to exposed to unauthorized access and manipulation.

## Response

Remediation Instructions: Navigate to the agent's management page. Select the affected agent. Open the agent's security or authentication settings. Enable an authentication mechanism for the agent. Save and publish the updated agent configuration.
