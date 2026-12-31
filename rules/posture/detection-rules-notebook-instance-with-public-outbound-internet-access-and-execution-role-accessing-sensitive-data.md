# Notebook Instance with Public Outbound Internet Access and Execution Role Accessing Sensitive Data
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AMAZON_SAGEMAKER_NOTEBOOK_INSTANCE
Clouds: AWS
GenFinding: no
Tactic: TA0010 (TA0010)
Tech: T1567 (T1567)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/notebook-instance-with-public-outbound-internet-access-and-execution-role-accessing-sensitive-data

## Description

Identifies SageMaker Notebook Instances with public outbound internet access whose execution role has read access to sensitive data assets. The combination of direct internet access and sensitive data permissions creates a data exfiltration risk.

## Remediation

Manual steps: AWS SageMaker Notebook Instance - Disable direct internet access by recreating the notebook instance in a VPC without a public route: Navigate to the Amazon SageMaker console. In the left navigation pane, under Notebook, choose Notebook instances. Note the current configuration of the {entity} notebook instance. Stop the notebook instance, then click Create notebook instance to create a new one with the same configuration. Under Network, select a VPC and a private subnet (one without a public internet route). Once a VPC is selected, set Direct internet access to Disable. Ensure the VPC has the necessary VPC endpoints (e.g., S3, SageMaker) so the notebook can still access required AWS services. Delete the original notebook instance once the new one is verified. AWS SageMaker Notebook Instance - Narrow the permissions of the existing execution role so it can no longer read the sensitive data: Navigate to the AWS IAM console and select Roles. Search for and open the {entity} role. Under Permissions, review the attached and inline policies for statements that allow read actions on {entity} sensitive data assets. Remove those statements, or narrow their resources, so the role can no longer read the sensitive data assets. Before saving, verify that no other resource (notebook instance, SageMaker domain, or other service) relies on the removed access. AWS SageMaker Notebook Instance - Replace the execution role with a least-privilege role that does not have access to sensitive data: Navigate to the Amazon SageMaker console. In the left navigation pane, under Notebook, choose Notebook instances. Select the {entity} notebook instance. If the notebook instance is running, click Stop and wait for it to stop. Click Edit. Under Permissions and encryption, replace the current IAM role {entity} with a least-privilege IAM role that does not have read access to the sensitive storage assets. Click Update notebook instance to save the changes.
