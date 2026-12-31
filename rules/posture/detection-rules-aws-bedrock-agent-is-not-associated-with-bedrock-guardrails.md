# AWS Bedrock agent is not associated with Bedrock guardrails
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_BEDROCK_AGENT_ALIAS
Clouds: AWS
FID: 60001476
FType: AWS Bedrock agent is not associated with Bedrock guardrails
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-bedrock-agent-is-not-associated-with-bedrock-guardrails

## Description

AWS Bedrock agents lacking association with Bedrock Guardrails pose a significant security risk. Failure to link Guardrails exposes generative AI applications to uncontrolled behavior and potential misuse. Bedrock Guardrails offer crucial governance and compliance controls for generative AI applications. Without this association, models can generate inappropriate or harmful outputs, leading to data breaches, reputational damage, or legal repercussions. Untrusted user inputs could easily exploit this misconfiguration. The impact of this misconfiguration includes non-compliance with internal policies or external regulations, potentially resulting in hefty fines or legal action. Establishing Guardrails ensures responsible AI usage, mitigating risks related to inappropriate content generation, data leakage, and malicious activities. To remediate this, ensure all AWS Bedrock agents are explicitly associated with appropriate Bedrock Guardrails. Regularly review and update Guardrail configurations to reflect evolving security needs and regulatory requirements. Implement monitoring to detect and promptly address any disassociations.

## Remediation

To associate the aws bedrock agent with the bedrock guardrail, perform the following actions: Log in to the AWS console. and Navigate to Amazon Bedrock console available at https://console.aws.amazon.com/bedrock/. In the navigation panel, under 'Builder tools', select 'Agents'. In the Agents, Click on the agent that is reported. Click on the 'Edit in Agent Builder' button on the right corner. In the Agent builder window, Under the 'Guardrail details' section click 'Edit' and select the name and version of the Amazon Bedrock guardrail created previously or click on the link to Create a new guardtrail. Choose 'Save and exit' to attach the selected guardrail to your Amazon Bedrock agent.
