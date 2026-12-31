# AWS IAM support access policy is not associated to any role
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000371
FType: AWS IAM support access policy is not associated to any role
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-support-access-policy-is-not-associated-to-any-role

## Description

Unattached AWS IAM support access policies pose a significant security risk by allowing potentially unauthorized access to sensitive account information and resources. These policies, granting broad access for support purposes, become vulnerabilities if not explicitly associated with a defined role, increasing the risk of lateral movement and data breaches. The AWS IAM service allows the creation of support access policies. These policies grant extensive privileges, intended solely for use by AWS support personnel. However, if such a policy isn't attached to a specific role, any user with access to the policy can potentially leverage its permissions. This misconfiguration can lead to unauthorized access to sensitive data, system modifications, and escalation of privileges, enabling attackers to compromise the entire AWS environment. Failure to associate support access policies with defined roles results in uncontrolled access to AWS resources. This lack of control undermines the principle of least privilege, significantly expanding the attack surface and impacting the organization's security posture. Effective management of these policies is critical to prevent unauthorized access and maintain a secure cloud environment. To mitigate this risk, all AWS IAM support access policies must be explicitly attached to specific roles with clearly defined responsibilities. Regularly review and audit IAM policies, ensuring they're only associated with legitimate roles and users. Implement a robust access control system to prevent accidental or malicious creation of unattached policies. Regularly review and update your AWS security posture to mitigate this and other risks.

## Remediation

Log in to AWS console 2.Go to service IAM under Services panel. 3.From left panel click on 'Policies' 4.Search for the existence of a support policy 'AWSSupportAccess' 5.Create a IAM role 6.Attach 'AWSSupportAccess' managed policy to the created IAM role
