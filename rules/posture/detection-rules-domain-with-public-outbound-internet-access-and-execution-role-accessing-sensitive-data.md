# Domain with Public Outbound Internet Access and Execution Role Accessing Sensitive Data
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AMAZON_SAGEMAKER_DOMAIN
Clouds: AWS
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1567 (T1567)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-with-public-outbound-internet-access-and-execution-role-accessing-sensitive-data

## Description

Identifies SageMaker Domains configured with PublicInternetOnly network access where an execution role has read access to sensitive data assets, creating a data exfiltration risk.

## Remediation

Manual steps: AWS SageMaker Domain - Switch the domain to VpcOnly network mode to prevent direct internet access: Navigate to the Amazon SageMaker console. In the left navigation pane, under Environment configuration, choose Domains. Select the {entity} domain and open the Domain settings tab. Stop all running applications in the domain (user profile apps, shared apps and space apps). AWS does not allow changing the network mode while applications are running. In the Network section, click Edit and change the Network mode to VPC only. Select private subnets (ones without a public internet route) and a security group. Ensure the VPC has the necessary VPC endpoints (e.g., S3, SageMaker) so the applications can still access required AWS services. Click Submit to save the changes. Start the applications again. AWS SageMaker Domain - Remove sensitive data access from the execution role(s): Navigate to the AWS IAM console and select Roles. Search for and open each of the roles {entity}. Under Permissions, review the policies that grant read access to sensitive data assets. Remove the statements, or narrow their resources, so the role can no longer read the sensitive data assets. Before saving, verify that no other user profile, space, or service that runs as these roles relies on the removed access. AWS SageMaker Domain - Replace the domain and/or space execution role(s) with a least-privilege role that does not have access to sensitive data: Navigate to the Amazon SageMaker console. In the left navigation pane, under Environment configuration, choose Domains. Select the {entity} domain and open the Domain settings tab. In the Authentication and permissions section, click Edit. Replace each role listed in {entity} wherever it is configured, the Default execution role and/or the Space execution role, with a least-privilege IAM role that does not have read access to the sensitive storage assets. Only the settings that use one of these roles need to change. Click Submit to save the changes. Stop and restart (or delete and recreate) any running applications that were using the previous role, as active apps retain their original execution role until restarted.
