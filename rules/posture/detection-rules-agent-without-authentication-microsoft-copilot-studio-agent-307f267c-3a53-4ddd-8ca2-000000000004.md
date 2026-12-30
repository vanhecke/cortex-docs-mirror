# Agent without Authentication

ID: posture/detection-rules-agent-without-authentication-microsoft-copilot-studio-agent-307f267c-3a53-4ddd-8ca2-000000000004
Severity: Medium
Type: Detection
MITRE: T1133 (T1133) (T1133)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies an agent that currently operates without any configured authentication mechanism. This lack of authentication presents a security risk, leaving the agent and potentially the applications it connects to exposed to unauthorized access and manipulation.

## Response

Manual steps: Microsoft Copilot Studio Agent - Enable authentication on agent: Navigate to the Microsoft Copilot Studio page. Select the agent {entity}. On the agent page, click on Settings. In the Settings menu, click on Security. Click on authentication. In the Authentication menu, select Authenticate with Microsoft. Click Save to apply the changes.
