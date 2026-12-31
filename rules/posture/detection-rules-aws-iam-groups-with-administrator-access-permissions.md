# AWS IAM Groups with administrator access permissions
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_GROUP
Clouds: AWS
FID: 60000421
FType: AWS IAM Groups with administrator access permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-groups-with-administrator-access-permissions

## Description

Excessive permissions assigned to AWS IAM groups pose a significant security risk. An IAM group with administrator access allows all its members unrestricted control over the AWS account, creating a large attack surface. The AWS Identity and Access Management (IAM) service manages user access to AWS resources. Granting administrator access to an IAM group, instead of employing the principle of least privilege, bypasses crucial security controls. This misconfiguration exposes the entire AWS environment to unauthorized modifications, data breaches, and service disruptions. Attackers gaining access to a member account within such a group could easily compromise the entire account. A compromised IAM group with administrator access can lead to complete account takeover, resulting in data exfiltration, service disruption, and significant financial loss. Restricting access to only necessary permissions reduces the impact of a compromised account. Least privilege access ensures that even if an account is compromised, the attacker's actions are limited, minimizing the potential damage. To mitigate this risk, implement the principle of least privilege. Assign only the necessary permissions to IAM groups and individual users. Regularly review and update IAM group permissions, removing unnecessary access. Utilize AWS IAM roles for temporary access to specific resources instead of granting long-term administrative permissions to groups. Employ multi-factor authentication (MFA) for all IAM users to add an extra layer of security.

## Remediation

Log in to AWS console Navigate to IAM service Click on 'User Groups' Click on reported IAM group Under 'Managed Policies' click on 'Detach Policy' which is having excessive permissions and assign a limited permission policy as required for a particular group OR Under 'Inline Policies' click on 'Edit Policy' or 'Remove Policy' and assign a limited permission as required for a particular group
