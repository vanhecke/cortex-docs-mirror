# Agent without Model Armor
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: GEMINI_ENTERPRISE_AGENT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-without-model-armor-gemini-enterprise-agent-c9e7d8f0-4b3c-4e5f-b1c2-7d8e9f0a1b2c

## Description

We've identified an agent that does not have an agent platform guard enabled. Platform guards provide a critical layer of protection by inspecting and filtering prompts and responses for harmful content, prompt injection attacks, and sensitive data leakage. Without it, the agent is exposed to adversarial inputs and uncontrolled data disclosure.

## Remediation

Remediation Instructions: Sign in to the Google Cloud Console at console.cloud.google.com. Navigate to Vertex AI > Agent Builder and select the affected agent. Open the agent's Settings or Safety & Security configuration tab. Locate the Model Armor (Agent Platform Guard) section and toggle it to Enabled. Configure the desired protection policies: enable prompt injection detection, sensitive data filtering, and harmful content blocking. Click Save to apply the changes. Verify that Model Armor is active by reviewing the agent's security settings summary.
