# AWS IAM Roles with Administrator Access Permissions
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_ROLE
Clouds: AWS
FID: 60000422
FType: AWS IAM Roles with Administrator Access Permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-roles-with-administrator-access-permissions

## Description

AWS IAM roles with 'AdministratorAccess' permissions present a significant security risk. Unrestricted access granted to users assuming these roles allows complete control over the AWS environment, enabling unauthorized modifications and data breaches. The IAM service allows assigning roles with specific permissions to users or services. Granting 'AdministratorAccess' provides excessive privileges, bypassing the principle of least privilege. This misconfiguration could lead to attackers gaining complete control if credentials are compromised or if a malicious actor assumes the role. An attacker with 'AdministratorAccess' can modify security settings, delete resources, access sensitive data, and potentially launch further attacks against other systems. Implementing least privilege ensures only necessary permissions are granted, limiting the damage from potential compromises. Mitigate this risk by replacing 'AdministratorAccess' with granular, role-based permissions. Regularly review and update IAM roles to ensure they contain only the necessary permissions for their intended purpose.

## Remediation

Log in to AWS console Navigate to IAM service Click on Roles Click on reported IAM role Under 'Permissions policies' click on 'X' to detach or remove the policy having excessive permissions and assign a limited permission policy as required for a particular role.
