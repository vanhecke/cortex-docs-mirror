# AWS IAM policy allows decryption actions on all KMS keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_POLICY
Clouds: AWS
FID: 60000568
FType: AWS IAM policy allows decryption actions on all KMS keys
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-policy-allows-decryption-actions-on-all-kms-keys

## Description

An AWS IAM policy granting 'kms:Decrypt' and 'kms:ReEncryptFrom' access to all KMS keys presents a significant security risk. This broad access allows unauthorized decryption of sensitive data should an attacker compromise a user with such permissions. The AWS KMS service manages encryption keys, and the 'kms:Decrypt' and 'kms:ReEncryptFrom' permissions control access to decryption functionality. Granting these permissions broadly allows any user with the policy to decrypt any data protected by the KMS keys, irrespective of their role or need-to-know basis. This misconfiguration exposes sensitive data to unauthorized access and potential data breaches. Such excessive permissions increase the impact of a compromised account. A successful attack could lead to the exfiltration of highly sensitive data, causing significant financial losses, reputational damage, and regulatory non-compliance. Implementing the principle of least privilege mitigates this risk by limiting access to only necessary keys and actions. To remediate this, implement granular access control. Identify the minimum set of KMS keys required for each user and role. Grant only the required 'kms:Decrypt' and 'kms:ReEncryptFrom' permissions for those specific keys. Regularly review and update these permissions to ensure they remain aligned with the user's responsibilities and minimize the attack surface.

## Remediation

To allow a user to encrypt and decrypt with any CMK in a specific AWS account; refer following example: https://docs.aws.amazon.com/kms/latest/developerguide/customer-managed-policies.html#iam-policy-example-encrypt-decrypt-one-account To allow a user to encrypt and decrypt with any CMK in a specific AWS account and Region; refer following example: https://docs.aws.amazon.com/kms/latest/developerguide/customer-managed-policies.html#iam-policy-example-encrypt-decrypt-one-account-one-region To allow a user to encrypt and decrypt with specific CMKs; refer following example: https://docs.aws.amazon.com/kms/latest/developerguide/customer-managed-policies.html#iam-policy-example-encrypt-decrypt-specific-cmks
