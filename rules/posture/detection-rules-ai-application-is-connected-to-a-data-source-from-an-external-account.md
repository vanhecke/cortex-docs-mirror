# AI Application Is Connected to a Data Source from an External Account
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AWS_BEDROCK_AGENT_ALIAS
Clouds: AWS
GenFinding: no
Tactic: TA0008 (TA0008)
Tech: T1080 (T1080)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-application-is-connected-to-a-data-source-from-an-external-account

## Description

The AI application is connected to a data source from an external account. This setup poses significant risks to data integrity and validation, as external data sources may introduce inaccuracies, malicious payloads, or unauthorized content. Ensuring proper validation and securing the data ingestion pipeline is critical to maintaining the accuracy and trustworthiness of the AI application's outputs. This exposure enables a model poisoning attack. Model poisoning occurs when an attacker manipulates the training data of an AI model so that it incorporates incorrect patterns and biases. This is typically achieved by introducing or amplifying malicious data in the dataset that the model trains on. As the model learns from this tainted data, it begins to produce erroneous or skewed outputs. These corrupted outputs can manifest as reduced accuracy, misclassifications, or functional impairments across the model's applications, ultimately compromising the reliability and effectiveness of AI-driven decisions.

## Remediation

Manual steps: AWS Bedrock Agent Alias - Detach the knowledge base from the agent: Navigate to the AWS Bedrock console. In the left navigation pane, choose Agent aliases. Select the agent {entity}. Click Edit in Agent Builder. Under Knowledge Bases select the knowledge base {entity} and click Delete.
