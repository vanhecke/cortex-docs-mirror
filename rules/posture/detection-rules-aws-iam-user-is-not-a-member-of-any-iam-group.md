# AWS IAM user is not a member of any IAM group
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_USER
Clouds: AWS
FID: 60000626
FType: AWS IAM user is not a member of any IAM group
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-user-is-not-a-member-of-any-iam-group

## Description

An AWS IAM user lacking membership in any IAM group presents a security risk. This misconfiguration complicates permission management and auditing, hindering effective security monitoring and control. The AWS Identity and Access Management (IAM) service allows users to manage access to AWS resources. IAM groups enable efficient permission management by assigning permissions to the group, then adding users to that group. Without group membership, each user requires individual permission assignment, leading to inconsistencies, potential privilege escalation, and difficulty in tracking access. An attacker could exploit this to gain unauthorized access. This misconfiguration increases the risk of mismanaged privileges and security oversights, impacting compliance and potentially leading to data breaches or unauthorized resource access. Proper group management simplifies administration, improves auditing, and reduces the attack surface. To mitigate this, ensure all IAM users belong to at least one IAM group. Regularly review group memberships and permissions. Utilize least privilege principles when assigning permissions to groups, and leverage IAM roles for temporary access instead of directly granting permissions to users.

## Remediation

To add a user to an IAM user group (console) Sign in to the AWS Management Console and open the IAM console at https://console.aws.amazon.com/iam/ In the navigation pane, choose 'Users' under the 'Access management' section and then choose the name of the user that is reported Choose the 'Groups' tab and then choose 'Add user to groups'. Select the check box next to the groups under 'Group Name' according to your requirements. Choose 'Add user to group(s)'.
