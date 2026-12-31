# AI Agent Uses a Sensitive Model and Is Not Enforced with Instructions
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AZURE_AI_FOUNDRY_AGENT
Clouds: AZURE
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1213 (T1213)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-agent-uses-a-sensitive-model-and-is-not-enforced-with-instructions

## Description

Identifies Microsoft Foundry Agents which which don't have instructions and use a model that was fine-tuned on sensitive data. Besides determining the agent's behavior, instructions can be used to prevent it from output sensitive data and the lack of them creates a risk that the agent will leak such information. This can be achieved by explicitly using instructions that dictate which data the agent must not output.

## Remediation

Manual steps: Azure AI Foundry Agent - Set instructions for the agent: Navigate to the Microsoft Foundry dashboard in the Azure environment. Select the {entity} Foundry Account and click Go to Foundry portal. Select the {entity} project and click Go to project. On the left panel navigate to agents, and select the {entity} agent. Under Instructions Generate a relevant, strict instructions to the agent that define its purpose. Make sure to include instructions that prevents the agent from output sensitive data. Azure AI Foundry Agent - Switch to a non sensitive model: Navigate to the Microsoft Foundry dashboard in the Azure environment. Select the {entity} Foundry Account and click Go to Foundry portal. Select the {entity} project and click Go to project. On the left panel navigate to agents, and select the {entity} agent. Under Deployments choose a deployment that hosts a non sensitive model.
