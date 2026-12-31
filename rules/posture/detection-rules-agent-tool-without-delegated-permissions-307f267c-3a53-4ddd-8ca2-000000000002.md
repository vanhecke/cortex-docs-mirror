# Agent Tool without Delegated Permissions
Sev: Medium
Type: Detection
Cat: POSTURE
Module: SSPM
Assets: MS_COPILOT_STUDIO_AGENT_TOOL; SERVICENOW_AI_STUDIO_AGENT_TOOL
FID: 180000007
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1548 (T1548)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-tool-without-delegated-permissions-307f267c-3a53-4ddd-8ca2-000000000002

## Description

Identifies an agent tool that is operating without delegated authentication. This configuration means the tool does not run with the end-user credentials, potentially granting users indirect access to resources they would not normally be authorized to access.

## Remediation

Manual steps: ServiceNow AI Studio Agent Tool - Enable delegated authentication on agent tool: Navigate to the ServiceNow AI Studio page. Open the subflow tool {entity}. In the subflow properties, under Advanced Options, change the Run As setting from System User to User who initiates session. Save and publish the updated subflow configuration. Microsoft Copilot Studio Agent Tool - Enable delegated authentication on agent tool: Navigate to the Microsoft Copilot Studio page. Select the agent that owns the tool {entity}. On the agent page, select the tool {entity}. In the tool menu, click on Additional details, then click on Credentials to use. Select End user credentials. Click Save to apply the changes.
