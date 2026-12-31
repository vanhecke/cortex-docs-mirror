# Public KMS Key Used to Encrypt Sensitive Data
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: AWS_KMS_KEY_ROTATION_STATUS
Clouds: AWS
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1537 (T1537)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/public-kms-key-used-to-encrypt-sensitive-data

## Description

This rule detects public KMS keys that are being used to encrypt sensitive data. Using publicly accessible encryption keys undermines the security of encrypted data by increasing the risk of key misuse or unauthorized decryption. All encryption keys used for sensitive assets should be tightly controlled and restricted to trusted organizational entities.

## Remediation

Manual steps: AWS KMS Key Rotation Status - Remove the public access to the KMS: Navigate to the Key Management Service (KMS) dashboard in the AWS environment. On the left panel, click on Customer managed keys. Select the KMS key {entity}. Under the Key policy tab, click on Edit to modify permissions. Remove any statements that allow public or overly broad access, then click Save changes. It is also recommended to rotate the key if automatic rotation is not enabled or if compromise is suspected.
