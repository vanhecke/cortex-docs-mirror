# Encryption Key Marked for Deletion Used to Encrypt Sensitive Data Assets
Sev: High
Type: Detection
Cat: DATA
Module: DSPM
Assets: AWS_KMS_KEY_ROTATION_STATUS
Clouds: AWS
GenFinding: no
Tactic: TA0040 (TA0040)
Tech: T1485 (T1485)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/encryption-key-marked-for-deletion-used-to-encrypt-sensitive-data-assets

## Description

This rule detects encryption keys that are marked for deletion but are still in use to protect sensitive data assets. When a key is scheduled for deletion, continued reliance on it introduces the risk of irreversible data loss. Additionally, such keys can be targeted in ransomware attacks to accelerate impact or obstruct recovery, especially if threat actors gain control over encryption workflows. Organizations should proactively re-encrypt sensitive data with valid, managed keys before key deletion takes effect.

## Remediation

Manual steps: AWS KMS Key Rotation Status - Cancel key deletion and re-encrypt data with an active key: Navigate to the Key Management Service (KMS) dashboard in the AWS environment. On the left panel, click on Customer managed keys. Locate and select the KMS key {entity} that is marked for deletion. At the top of the key details page, click on Cancel key deletion to restore the key to active status.
