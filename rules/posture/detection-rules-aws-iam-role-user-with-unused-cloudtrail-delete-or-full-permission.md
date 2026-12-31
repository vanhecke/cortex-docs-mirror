# AWS IAM role/user with unused CloudTrail delete or full permission
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_SERVICE_LAST_ACCESSED_DETAILS
Clouds: AWS
FID: 60000492
FType: AWS IAM role/user with unused CloudTrail delete or full permission
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-role-user-with-unused-cloudtrail-delete-or-full-permission

## Description

AWS IAM roles or users possessing unnecessary 'cloudtrail:DeleteTrail' or 'cloudtrail:*' permissions present a significant security risk. These excessive permissions could enable malicious actors to delete CloudTrail logs, hindering forensic investigations and compliance efforts. CloudTrail logs are crucial for security monitoring and auditing. Unnecessary permissions assigned to 'cloudtrail:DeleteTrail' or 'cloudtrail:PutEvent' allow unauthorized modification or deletion of audit logs, potentially concealing malicious activity. Attackers could exploit this misconfiguration to cover their tracks, making incident response significantly more challenging. The impact of this misconfiguration is the loss of crucial audit data, jeopardizing security posture and regulatory compliance. Maintaining comprehensive audit trails is vital for identifying and responding to security incidents effectively. Least privilege access ensures that only necessary permissions are granted, minimizing the potential impact of compromised credentials. Implement a least privilege access model for all IAM roles and users. Regularly review and revoke unused permissions, focusing on removing 'cloudtrail:DeleteTrail' and 'cloudtrail:*' permissions unless explicitly required for legitimate operational tasks.

## Remediation

Manual steps: AWS IAM Service Last Accessed Details - Manual remediation steps: If Roles with unused CloudTrail delete permission, Log in to AWS console Navigate IAM service Click on Roles Click on reported IAM role In the Permissions tab, Under the 'Permissions policies' section, Remove the policies which have CloudTrail permissions or Delete role if is not required. If Users with unused CloudTrail delete permission, Log in to AWS console Navigate IAM service Click on Users Click on reported IAM user In the Permissions tab, Under the 'Permissions policies' section, Remove the policies which have CloudTrail permissions or Delete user if is not required.
