# AWS Cognito service role with wide privileges does not validate authentication
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_ROLE
Clouds: AWS
FID: 60000860
FType: AWS Cognito service role with wide privileges does not validate authentication
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cognito-service-role-with-wide-privileges-does-not-validate-authentication

## Description

Unvalidated authentication in an AWS Cognito service role with excessive privileges allows unauthorized access to AWS resources. AWS Cognito manages user identities for applications. A Cognito service role defines permissions for services accessing resources; the 'amr' field indicates authentication method. If 'amr' lacks authentication validation, an unauthenticated user with a valid token can assume the role. A role with excessive privileges ('*' wildcard in action and resource) enables lateral movement and widespread unauthorized access. Impact includes data breaches, account compromise, and service disruption. Restricting Cognito service role privileges according to least privilege principles mitigates this risk, preventing unauthorized access and improving security posture. Implement least privilege: Restrict Cognito service roles to only necessary actions and resources. Avoid using '*' wildcards. Regularly review and update permissions to ensure they remain appropriate. For guest access, assign a dedicated role with minimal privileges.

## Remediation

To remove the policy which have excessive permission from the guess access role, Log in to the AWS console. Navigate to the IAM service. Click on Roles. Click on the reported IAM role. Under 'Permissions policies' section, remove the policy having excessive permissions and assign a limited permission policy as required for a particular role.
