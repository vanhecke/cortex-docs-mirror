# AWS IAM password policy does not have a lowercase character
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_PASSWORD_POLICY
Clouds: AWS
FID: 60000010
FType: AWS IAM password policy does not have a lowercase character
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-password-policy-does-not-have-a-lowercase-character

## Description

IAM password policies lacking a lowercase character requirement represent a significant security misconfiguration. This weakness allows attackers to utilize easily guessable passwords, increasing the risk of unauthorized access to AWS resources. The AWS IAM service manages user identities and permissions. A poorly configured password policy, specifically one without a lowercase character requirement, drastically reduces password complexity. Attackers can leverage password-cracking tools to quickly bypass such weak passwords, potentially gaining control of accounts and associated resources. Compromised accounts could lead to data breaches, unauthorized resource modifications, or even complete account takeover. Enforcing a strong password policy, including lowercase characters, significantly improves the resilience against brute-force attacks and unauthorized access attempts. This best practice protects sensitive data and maintains the integrity of AWS environments. To mitigate this misconfiguration, immediately enforce a comprehensive password policy that mandates a minimum password length, the use of uppercase and lowercase characters, numbers, and symbols. Regularly review and update these policies to maintain optimal security posture and consider enabling multi-factor authentication (MFA) for enhanced protection.

## Remediation

Manual steps: AWS IAM Password Policy - Manual remediation steps: Login to the AWS console and navigate to the 'IAM' service. On the left navigation panel, Click on 'Account Settings' check 'Require at least one lowercase letter'. Click on 'Apply password policy'
