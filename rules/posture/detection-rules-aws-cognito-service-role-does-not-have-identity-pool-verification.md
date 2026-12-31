# AWS Cognito service role does not have identity pool verification
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_ROLE
Clouds: AWS
FID: 60000862
FType: AWS Cognito service role does not have identity pool verification
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-cognito-service-role-does-not-have-identity-pool-verification

## Description

AWS Cognito service roles lacking identity pool verification represent a significant security risk. Failure to validate the 'aud' claim in the Cognito service role trust policy allows tokens intended for one audience to access resources meant for another. The Cognito service manages user identities and access. Its service roles define permissions for accessing resources. Without 'aud' claim validation, attackers could potentially forge or manipulate tokens to gain unauthorized access to sensitive data or resources. This could lead to data breaches, account takeovers, and escalated privileges. A misconfiguration in the 'aud' claim validation exposes the entire application's resources to unauthorized access. Enforcing this claim ensures that only valid tokens, intended for the specific application, can access its resources, maintaining strong access controls and minimizing the attack surface. To mitigate this risk, ensure all Cognito service roles include the 'aud' claim in their trust policies. Regularly audit Cognito configurations and implement automated checks to identify and remediate any missing 'aud' claim validations. This proactive approach will strengthen security and prevent unauthorized access.

## Remediation

To mitigate the absence of 'aud' claim validation in service roles associated with Cognito identity pools, follow these steps: Sign in to the AWS Management Console and open the IAM console at https://console.aws.amazon.com/iam/. In the navigation pane of the IAM console, choose 'Roles'. In the list of roles in account, choose the name of the role that is reported. Choose the 'Trust relationships' tab, and then choose 'Edit trust policy'. Edit the trust policy, add a condition to verify that the 'aud' claim matches the expected identity pool. Click 'Update Policy'. Refer to the below link to add the required aud validation in service roles https://docs.aws.amazon.com/cognito/latest/developerguide/role-based-access-control.html#creating-roles-for-role-mapping
