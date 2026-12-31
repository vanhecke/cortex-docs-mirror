# AWS root account activity detected in last 14 days
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_CREDENTIAL_REPORT
Clouds: AWS
FID: 60000874
FType: AWS root account activity detected in last 14 days
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-root-account-activity-detected-in-last-14-days

## Description

AWS root account activity within the last 14 days indicates a potential security risk. Excessive root account usage increases the likelihood of credential compromise and unauthorized access to all AWS resources. The AWS root account possesses complete administrative privileges across all services and resources. Using it for routine tasks violates the principle of least privilege, significantly increasing the attack surface. Compromise of the root account credentials grants attackers complete control, enabling data breaches, service disruptions, and malicious configuration changes. A compromised root account results in complete account takeover, leading to severe financial and reputational damage. Following the principle of least privilege by minimizing root account usage and employing multi-factor authentication drastically reduces the impact of a potential breach. Mitigate this risk by creating and using IAM users with least privilege access for day-to-day tasks. Enable multi-factor authentication (MFA) for the root account. Regularly review and rotate access keys, and avoid hardcoding credentials in scripts or applications.

## Remediation

Manual steps: AWS IAM Credential Report - This remediation plan addresses the detection of AWS root account activity within the last 14 days. The AWS root account possesses unrestricted access to all AWS services and resources, making it a high-risk target. Utilizing the root account for routine tasks increases the likelihood of accidental credential exposure or unauthorized modifications. To mitigate this risk, it's crucial to minimize root account usage and implement robust security measures: Delete Access Keys: If any access keys are associated with the root account, delete or deactivate according to your requirement. Follow these steps: Sign in to the AWS Console as the root user. In the upper right corner of the console, choose your account name or number and then choose 'Security Credentials'. In the Access keys section, select the access key that you want to delete, and then, under Actions, choose Delete. On the Delete dialog box, choose Deactivate, enter the access key ID to confirm you want to delete it, and then choose Delete. Restrict Root Account Console Access: Limit the use of the root account console to essential administrative tasks. Consider using IAM users with specific permissions for routine operations. Note: Carefully review and test these steps before implementation. Deleting access keys is irreversible and may impact existing applications or services that rely on them. Ensure you have appropriate backup and recovery plans in place. Alternatively, You can temporarily disable an AWS access key by deactivating it, which denies all access until you choose to reactivate it later. CLI code: AWS IAM Credential Report - This command deletes the access key associated with the root user, reducing the risk of unauthorized access. You must sign in as the AWS account root user, You can't perform these steps as an IAM user or role: aws iam delete-access-key --access-key-id ${entity}
