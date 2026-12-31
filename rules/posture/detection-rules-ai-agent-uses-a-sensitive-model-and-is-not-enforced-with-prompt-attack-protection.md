# AI Agent Uses a Sensitive Model and Is Not Enforced with Prompt Attack Protection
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
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-agent-uses-a-sensitive-model-and-is-not-enforced-with-prompt-attack-protection

## Description

Identifies Microsoft Foundry Agents which which don't have instructions and use a model that was fine-tuned on sensitive data. Besides determining the agent's behavior, instructions can be used to prevent it from output sensitive data and the lack of them creates a risk that the agent will leak such information. This can be achieved by explicitly using instructions that dictate which data the agent must not output.

## Remediation

Manual steps: Azure AI Foundry Agent - Change the content filter of the agent's deployment: Navigate to the Microsoft Foundry dashboard in the Azure environment. Select the {entity} Foundry Account and click Go to Foundry portal. Select the {entity} project and click Go to project. On the left panel navigate to Models + endpoints, and select the {entity} deployment. Select Edit and Under Content filter select a content filter that has Jailbreak protection enabled, and click Submit Changes. Azure AI Foundry Agent - Enable Jailbreak protection in the content filter: Navigate to the Microsoft Foundry dashboard in the Azure environment. Select the {entity} Foundry Account and click Go to Foundry portal. Select the {entity} project and click Go to project. On the left panel navigate to Guardrails + controls, and click on Content filters. Choose the {entity} content filter, and change the Prompt shields for jailbreak attacks setting to Annotate and block.
