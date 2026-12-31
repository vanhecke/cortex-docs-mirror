# AI Agent Uses Publicly Writeable Knowledge Base
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AWS_BEDROCK_AGENT_ALIAS
Clouds: AWS
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1659 (T1659)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-agent-uses-publicly-writeable-knowledge-base

## Description

The Bedrock agent is using a knowledge base which is sourced in a publicly writeable storage. This allows unauthorized users to modify the content of the knowledge base, potentially poisoning the agent's responses. This exposure enables a model poisoning attack. Model poisoning occurs when an attacker manipulates the training data of an AI model so that it incorporates incorrect patterns and biases. This is typically achieved by introducing or amplifying malicious data in the dataset that the model trains on. As the model learns from this tainted data, it begins to produce erroneous or skewed outputs. These corrupted outputs can manifest as reduced accuracy, misclassifications, or functional impairments across the model's applications, ultimately compromising the reliability and effectiveness of AI-driven decisions.

## Remediation

Manual steps: AWS Bedrock Agent Alias - Remove write access from the bucket hosting the knowledge base: Navigate to the Amazon S3 console. Select the bucket {entity}. Go to the Permissions tab. Under Block public access (bucket settings), ensure that all settings are enabled to block all public access. Under Access Control List (ACL), ensure that no public access is granted. Under Bucket Policy, verify that the policy does not allow public access. If it does, edit the policy to remove the statements that grant public write access.
