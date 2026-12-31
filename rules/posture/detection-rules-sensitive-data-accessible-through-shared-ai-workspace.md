# Sensitive Data Accessible Through Shared AI Workspace
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AMAZON_SAGEMAKER_DOMAIN; AMAZON_SAGEMAKER_SPACE
Clouds: AWS
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-data-accessible-through-shared-ai-workspace

## Description

This rule detects AI workspaces whose shared execution role can read sensitive data. In Amazon SageMaker AI, users of a domain run as the domain's default execution role unless their user profile overrides it, and all users of a shared space run as the space default execution role, a separate role configured on the domain. When that role can read sensitive data, every user of the workspace can read it too, regardless of their own permissions. This broadens access to sensitive data beyond the principle of least privilege and increases the risk of data leakage through notebooks, training jobs, and other workspace applications.

## Remediation

Manual steps: AWS SageMaker Domain - Remove sensitive data access from the execution role(s): Navigate to the AWS IAM console and select Roles. Search for and open each of the roles {entity}. Under Permissions, review the policies that grant read access to sensitive data assets. Remove the statements, or narrow their resources, so the role can no longer read the sensitive data assets. Before saving, verify that no other user profile, space, or service that runs as these roles relies on the removed access. AWS SageMaker Domain - Replace the domain's default execution role with a least-privilege role: Navigate to the Amazon SageMaker AI console and select Domains. Select the {entity} domain and open the Domain settings tab. Under Authentication and permissions, click Edit. Change the Default execution role to a role that does not have access to sensitive data, and grant sensitive data access only to specific user profiles that need it. Click Submit. AWS SageMaker Space - Remove sensitive data access from the shared space execution role: Navigate to the AWS IAM console and select Roles. Search for and open the {entity} role. Under Permissions, review the policies that grant read access to sensitive data assets. Remove the statements, or narrow their resources, so the role can no longer read the sensitive data assets. AWS SageMaker Space - Replace the space execution role with a least-privilege role: Navigate to the Amazon SageMaker AI console and select Domains. Select the domain with ID {entity}, which contains the {entity} shared space. Open the Domain settings tab. Under Authentication and permissions, click Edit. Change the Space execution role to one that does not have access to sensitive data, and click Submit. Restart the applications in the shared space so they use the new role.
