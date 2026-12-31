# AWS IAM password policy does not have password expiration period
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_PASSWORD_POLICY
Clouds: AWS
FID: 60000011
FType: AWS IAM password policy does not have password expiration period
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-password-policy-does-not-have-password-expiration-period

## Description

AWS IAM users lacking password expiration risk compromised credentials. Weak or reused passwords persist indefinitely, increasing the chance of unauthorized access. The IAM password policy governs user credential strength and lifecycle. Without an expiration period, compromised or weak passwords remain active indefinitely, allowing attackers persistent access to AWS resources. This increases the risk of data breaches, unauthorized resource modifications, and lateral movement within the AWS environment. A lack of password expiration significantly increases the impact of a compromised credential. Attackers can maintain persistent access, potentially leading to extensive data exfiltration, service disruption, or complete account takeover. Regular password changes mitigate this risk by limiting the window of opportunity for attackers. Implement a mandatory password expiration policy within IAM. Enforce regular password changes, ideally within a 90-day timeframe. Regularly review and update password complexity requirements to align with best practices. Employ multi-factor authentication (MFA) for all IAM users to add an extra layer of security.

## Remediation

Manual steps: AWS IAM Password Policy - Manual remediation steps: Login to the AWS console and navigate to the 'IAM' service. On the left navigation panel, Click on 'Account Settings' check 'Enable password expiration' and enter a password expiration period. Click on 'Apply password policy'
