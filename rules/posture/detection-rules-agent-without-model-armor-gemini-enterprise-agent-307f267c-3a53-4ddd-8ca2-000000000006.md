# Agent without Model Armor
Sev: Medium
Type: Detection
Cat: POSTURE
Module: SSPM
Assets: GEMINI_ENTERPRISE_AGENT
FID: 180000012
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/agent-without-model-armor-gemini-enterprise-agent-307f267c-3a53-4ddd-8ca2-000000000006

## Description

Identifies an agent that does not have an agent platform guard enabled. Platform guards provide a critical layer of protection by inspecting and filtering prompts and responses for harmful content, prompt injection attacks, and sensitive data leakage. Without it, the agent is exposed to adversarial inputs and uncontrolled data disclosure.

## Remediation

Manual steps: Gemini Enterprise Agent - Enable Model Armor for Gemini Enterprise agent: Sign in to the Google Cloud Console at console.cloud.google.com. Navigate to Vertex AI > Agent Builder and select the affected agent {entity}. Open the agent's Settings or Safety & Security configuration tab. Locate the Model Armor (Agent Platform Guard) section and toggle it to Enabled. Configure the desired protection policies: enable prompt injection detection, sensitive data filtering, and harmful content blocking as appropriate for your use case. Click Save to apply the changes. Verify that Model Armor is active by reviewing the agent's security settings summary.
