# Agent Tool without Guardrail
Sev: Low
Type: Detection
Cat: POSTURE
Module: SSPM
Assets: ANTHROPIC_AGENT_TOOL; ATLASSIAN_ROVO_AGENT_TOOL; BOX_AGENT_TOOL; GLEAN_AGENT_TOOL; SALESFORCE_AGENTFORCE_AGENT_TOOL; SERVICENOW_AI_STUDIO_AGENT_TOOL
FID: 180000009
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-tool-without-guardrail-307f267c-3a53-4ddd-8ca2-000000000003

## Description

Identifies agent tools that are operating without any guardrail configuration. Guardrails are platform-specific safety mechanisms — such as system instructions, topic restrictions, content filters, or role definitions — that constrain tool behavior. Without guardrails, tools may produce harmful outputs or be exploited to perform unauthorized actions on behalf of users.

## Remediation

Manual steps: Atlassian Rovo Agent Tool - Configure guardrail instructions for the agent tool: Navigate to the Atlassian Rovo agents page. Select the agent that owns the tool {entity}. Open the tool's configuration and locate the Instructions or Description field. Add explicit behavioral boundaries, scope restrictions, and safety instructions to define the tool's guardrail. Save and publish the updated tool configuration. ServiceNow AI Studio Agent Tool - Configure guardrail instructions for the agent tool: Navigate to the ServiceNow AI Studio page. Open the tool {entity}. Open the tool's configuration and locate the Role or System Prompt field. Add explicit behavioral boundaries, scope restrictions, and safety instructions to define the tool's guardrail. Save and publish the updated tool configuration. Box Agent Tool - Configure guardrail instructions for the agent tool: Navigate to the Box AI Studio page. Select the agent that owns the tool {entity}. Open the tool's configuration and locate the System Prompt or Instructions field. Add explicit behavioral boundaries, scope restrictions, and safety instructions to define the tool's guardrail. Save and publish the updated tool configuration. Anthropic Agent Tool - Configure guardrail instructions for the agent tool: Navigate to the Anthropic Console agents page. Select the agent that owns the tool {entity}. Open the tool's configuration and locate the Description field. Add explicit behavioral boundaries, scope restrictions, and safety instructions to define the tool's guardrail. Save and publish the updated tool configuration. Salesforce Agentforce Agent Tool - Configure guardrail instructions for the agent tool: In Salesforce Setup, navigate to Einstein > Einstein Generative AI > Agentforce Studio > Agentforce Agents. Select the agent that owns {entity}, click Open in Builder, and click Deactivate. Open the Subagent tab and select {entity} to edit. Add the Classification Description, Scope and Instructions fields to define the tool's guardrail. Save the changes and Activate the agent to publish the updated configuration. Glean Agent Tool - Configure guardrail instructions for the agent tool: Navigate to the Glean admin console and open the Agents section. Select the agent that owns the tool {entity}. Open the tool's configuration and locate the Description field. Add explicit behavioral boundaries, scope restrictions, and safety instructions to define the tool's guardrail. Save and publish the updated tool configuration.
