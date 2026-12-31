# AWS IAM password policy does not have a symbol
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_PASSWORD_POLICY
Clouds: AWS
FID: 60000015
FType: AWS IAM password policy does not have a symbol
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-password-policy-does-not-have-a-symbol

## Description

AWS IAM password policies lacking a symbol requirement create a significant security risk. Weak passwords lacking symbols are easily guessable, increasing the likelihood of unauthorized access to AWS resources. IAM password policies govern access to AWS accounts and services. Without enforcing symbol usage, attackers can exploit weak passwords to gain unauthorized access, potentially leading to data breaches, resource compromise, and financial losses. This misconfiguration weakens the overall security posture. A successful compromise resulting from a weak password could allow attackers to modify configurations, steal sensitive data, or deploy malware, impacting data integrity, confidentiality, and availability. Strong password policies with symbol requirements are crucial for mitigating these risks. To remediate, enforce a password policy requiring at least one symbol. Regularly review and update IAM password policies to align with evolving security best practices. Consider implementing multi-factor authentication (MFA) for an added layer of security.

## Remediation

Manual steps: AWS IAM Password Policy - Manual remediation steps: Login to the AWS console and navigate to the 'IAM' service. On the left navigation panel, Click on 'Account Settings' check 'Require at least one non-alphanumeric character'. Click on 'Apply password policy'
