# AWS IAM password policy allows password reuse
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_PASSWORD_POLICY
Clouds: AWS
FID: 60000014
FType: AWS IAM password policy allows password reuse
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-password-policy-allows-password-reuse

## Description

IAM password policies permitting password reuse create a significant security risk. Weak or reused passwords greatly increase the likelihood of unauthorized access to AWS accounts and resources. AWS IAM manages user access to AWS services. A permissive password reuse policy allows attackers to leverage previously compromised credentials to regain access, even if those credentials were initially revoked. This significantly weakens account security and could lead to data breaches or unauthorized resource modification. The impact of this misconfiguration is substantial. Compromised accounts can result in data exfiltration, service disruption, and financial loss. Enforcing strong password policies, including prohibiting password reuse, is critical for maintaining account security and minimizing the risk of successful attacks. To mitigate this risk, implement a strict password policy within IAM that prohibits password reuse. Regularly review and update IAM password policies to ensure they align with best practices. Implement multi-factor authentication (MFA) for all IAM users to further enhance security.

## Remediation

Manual steps: AWS IAM Password Policy - Manual remediation steps: Sign in to the AWS console and navigate to the 'IAM' service. Click on 'Account Settings', check 'Prevent password reuse'.
