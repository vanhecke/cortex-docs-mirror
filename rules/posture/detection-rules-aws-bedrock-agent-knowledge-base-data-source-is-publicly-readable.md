# AWS Bedrock Agent Knowledge Base Data Source Is Publicly Readable
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AWS_BEDROCK_AGENT_ALIAS
Clouds: AWS
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-bedrock-agent-knowledge-base-data-source-is-publicly-readable

## Description

Identifies AWS Bedrock AI agents whose knowledge-base data source is publicly readable. Public accessibility allows anyone on the internet to read the contents of the knowledge base, potentially exposing proprietary data, confidential documents, or sensitive business information that the AI agent relies on for its responses.

## Remediation

Manual steps: AWS Bedrock Agent Alias - Enable Block Public Access on bucket level and revoke read access in the bucket's policy: Navigate to the Amazon S3 console. Select the bucket {entity}. Go to the Permissions tab. Under Block public access (bucket settings), ensure that all settings are enabled to block all public access. Under Access Control List (ACL), ensure that no public access is granted. Under Bucket Policy, verify that the policy does not allow public read access (s3:GetObject). If it does, edit the policy to remove the statements that grant public read access.
