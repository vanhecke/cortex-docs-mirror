# AWS IAM policy allows assume role permission across all services
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000039
FType: AWS IAM policy allows assume role permission across all services
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-policy-allows-assume-role-permission-across-all-services

## Description

AWS IAM policies granting 'AssumeRole' permission across all services represent a significant security misconfiguration. Unrestricted access enables attackers to gain unauthorized privileges within multiple accounts, potentially leading to data breaches, lateral movement, and complete account compromise. The 'AssumeRole' action allows one IAM identity to temporarily assume the permissions of another, usually across different AWS accounts. Overly permissive policies that grant 'AssumeRole' access to all services create a large attack surface. An attacker gaining access to a single account with such a policy could easily pivot to other accounts, escalating privileges and potentially impacting the entire infrastructure. This misconfiguration severely increases the blast radius of a compromise. A breach in one account becomes a potential breach across all accounts with permissive 'AssumeRole' policies. Restricting 'AssumeRole' access to only specific services and accounts minimizes the impact of a potential compromise. Mitigate this risk by implementing least privilege access. Restrict 'AssumeRole' permissions to only the specific AWS services and accounts absolutely required. Regularly review and audit IAM policies, removing unnecessary permissions and enforcing the principle of least privilege. Utilize IAM roles and policies to restrict access to specific resources instead of granting broad permissions.

## Remediation

Log in to the AWS Console Navigate to the 'IAM' service. Identify the reported policy Change the Service element of the policy document to be more restrictive so that it only allows AssumeRole permission on select services.
