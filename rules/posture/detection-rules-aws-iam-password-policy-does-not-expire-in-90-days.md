# AWS IAM password policy does not expire in 90 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_PASSWORD_POLICY
Clouds: AWS
FID: 60000018
FType: AWS IAM password policy does not expire in 90 days
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-password-policy-does-not-expire-in-90-days

## Description

IAM users with passwords not expiring within 90 days present a significant security risk. Failure to enforce regular password changes increases the window of opportunity for attackers to exploit compromised credentials. The AWS IAM service manages user access to AWS resources. A weak password policy, lacking a 90-day expiration, allows attackers more time to guess or brute-force passwords after obtaining them through phishing or other means. This can lead to unauthorized access and potential data breaches. The impact of this misconfiguration is unauthorized access to AWS resources, potentially leading to data exfiltration, service disruptions, and financial loss. Regular password changes are crucial for mitigating the risk of credential compromise, minimizing the impact of successful attacks. To remediate, enforce a password expiration policy of 90 days or less for all IAM users. Regularly review and update IAM policies, ensuring all users adhere to the defined password expiration policy. Implement multi-factor authentication (MFA) for enhanced security.

## Remediation

Manual steps: AWS IAM Password Policy - Manual remediation steps: Login to the AWS console and navigate to the 'IAM' service. On the left navigation panel, Click on 'Account Settings' check 'Enable password expiration' and enter a password expiration period. Click on 'Apply password policy'
